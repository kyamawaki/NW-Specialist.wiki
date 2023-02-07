# VLAN
## Q1 ポートベースVLANの場合、スイッチのポートに所属するVLANの数はいくつか？
* ポートベースVLAN  
ポート単位にVLAN IDを割り当てるのでポート一つにVLANが一つ。
* タグベースVLAN  
フレームにVLAN IDを付与する方法。
## Q2 ポートVLANを設定した場合と設定していない場合で、スイッチを流れるフレーム構造は変化するか？
変化しない。（ポートとVLAN IDの紐づけはスイッチ内で完結し、フレーム構造は変わらない。）
## Q3　タグVLANが設定されたポートをなんというか？  
トランクポート  
ちなみに、ポートVLANのときは「アクセスポート」という。
## Q4 タグVLANのフレーム構造
<pre>
----------------------------------------------------------------------------------------------
| 宛先MACアドレス | 送信元MACアドレス |  VLANタグ   | タイプ     | データ           |  FCS       |
|  (6 octets)    |    (6 octets)    | (4 octets) | (2 octets) | (46-1500 octets) | (4 octets) |
-----------------------------------------------------------------------------------------------
</pre>
VLANタグの構成
* TPID(Tag Protocol Identifier)  
16 bit/IEEE802.1Qフレームであることを示す(0x8100固定)
* PCP(Priority Code Point)  
3 bit/IEEE802.1Pで定義されたフレームの優先度を示す情報。(0～7)
* CFI(Canonical Format Indicator)  
1 bit/アドレス形式を示す情報。イーサーネットの場合は0の値が入る。
* VID(VLAN Identifier)
12 bit/VLAN IDを示す情報。(0～4095)

## Q5 VLANタグの中でVLAN IDに使用されるのは何ビットか？
12ビット
## Q6 VLAN の最大数はいくつになるか？
2^12-2 = 4096-2 = 4094 (0x0000, 0xFFFは使えない）
## Q7 次の設定はポートVLANとタグVLANのどちらの設定か？
<pre>
// Interfaceコンフィギュレーションモードに変更。対象は100BASE-TXのInterface0/1
Switch(config)#interface fastEthernet 0/1
// Interface0/1をアクセスポートに設定（アクセスポートはポートVLANのポート）
Switch(config-if)#switchport mode access
// アクセスポートにVLANを割り当て
Switch(config-if)#switchport access VLAN 10
</pre>
一つのインタフェースにVLAN(10)が割り当てられているのでポートVLAN

