
Saysound Trix の実装に関する説明記事を現在執筆中ですが、思っていたより時間がかかりそうですので簡易的な説明のみ一旦こちらに記しておきます

## SosSetSoundEventParams / SosStartSoundEvent

UserMessage である

- `SosSetSoundEventParams`
- もしくは `SosStartSoundEvent`
 
には `packed_params` というプロパティが定義されています。

参照：[gameevents.proto](https://github.com/SteamDatabase/GameTracking-CS2/blob/9bb4eb3874c674ab6adbca6439ea135b3d506643/Protobufs/gameevents.proto#L91)

`packed_params` は再生時のパラメータに関連するバイト列を格納するもので、これを利用することでvsndevtsで指定されている（あるいはデフォルトのままの）再生パラメータの一部を動的にオーバーライドすることが出来ます。

## packed_params

ここでは `packed_params` に使用可能で Saysound の再生に活用可能なバイナリデータの書式を紹介します。

```
E9 54 60 BD 08 04 00 XX XX XX XX  // 音量の指定
A4 57 9A 92 08 04 00 XX XX XX XX  // ピッチの指定
96 5A 24 89 08 04 00 XX XX XX XX  // ディレイの指定

XX XX XX XX: float32 (little endian)
```

それぞれのパラメータは一つのfloatの値（XX...の部分）から構成されますが、一つのfloatパラメータにつき11バイトのデータを使用します。

- 音量・ピッチの指定
	- 1.0f → 100%
	- 2.0f → 音量なら200%、ピッチなら`@200`
- ディレイの指定
	- マイナスにすることで再生開始位置の指定が可能になります
	- -1.5f → 最初の1.5秒を飛ばして再生
- 複数のパラメータを同時指定する場合、単純につなげてOKです
	- `04`（もしくは`04 00`）の部分がデータサイズ（XXの長さ）指定部分なので、これが一致している限りセグフォは起きない
	- `SosStartSoundEvent`を使用する場合はもとからある部分を削除せず、追加すること

## 実装例

[SaysoundPlayer.cs#L53-L134](https://github.com/spitice/cs2-saysound-trix/blob/14a1715d1daa2f5a96513874f1595aaa6c9720bd/cs-saysound/SaysoundTrix/Saysound/SaysoundPlayer.cs#L53-L134)

```csharp
// SaysoundTrix/Saysound/SaysoundPlayer.cs より一部抜粋
var recipients = new RecipientFilter(_player);
var soundGuid = (int)_player.EmitSound(inst.Descriptor.SoundEventName, recipients);

using var ms = new MemoryStream();
using var writer = new BinaryWriter(ms);

// Volume
var volume = _db.GetSaysoundVolumeForPlayer(_player.SteamID);
if (volume != 100)
{
	writer.Write((UInt32)0xBD6054E9);
	writer.Write((Byte)8);
	writer.Write((Byte)4);
	writer.Write((Byte)0);
	writer.Write((float)volume * 0.01f);
}

// Pitch
if (inst.Pitch != 100)
{
	writer.Write((UInt32)0x929A57A4);
	writer.Write((Byte)8);
	writer.Write((Byte)4);
	writer.Write((Byte)0);
	writer.Write((float)inst.Pitch * 0.01f);
}

// Delay
if (inst.StartOffset.HasValue)
{
	writer.Write((UInt32)0x89245A96);
	writer.Write((Byte)8);
	writer.Write((Byte)4);
	writer.Write((Byte)0);
	writer.Write((float)-inst.StartOffset.Value);
}

writer.Close();
var packedParams = ms.ToArray();
if (packedParams.Length > 0)
{
	Server.NextFrame(() =>
	{
		var um = UserMessage.FromId(210);
		um.SetInt("soundevent_guid", soundGuid);
		um.SetBytes("packed_params", packedParams);
		um.Send(_player);
	});
}

// Stops
if (inst.StopDelay.HasValue)
{
	new Timers.Timer(inst.StopDelay.Value, () =>
	{
		var um = UserMessage.FromId(209);
		um.SetInt("soundevent_guid", soundGuid);
		um.Send(_player);
	}, Timers.TimerFlags.STOP_ON_MAPCHANGE);
}
```


より詳しい説明（ハッシュ値の計算に必要なseed値・マジックナンバーの見つけ方や`packed_params`のその他の活用方法）は完成できたら別記事として公開予定