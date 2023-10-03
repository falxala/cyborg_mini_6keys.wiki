**本ページはcyborg_mini_6keys購入者向けの組み立てガイドです。**  
  
この度は本キットをご購入、またはご検討いただきありがとうございます。  
  
早速ですがガイドを始めさせて頂きます。  
### STEP 0　準備
まず、最初に部品が全て揃っているかご確認ください。  
スイッチとキャップも付属していますので本キットのみで完成します。  
  
**本キット内容物**
* 基板3種（トッププレート、ミドルプレート、ボトムプレート）
* 3Dプリンタ製フレーム*1
* RP2040 ZERO*1
* スペーサー*5
* M3ボルト*5
* M3袋ナット*5
* ロータリーエンコーダ*1
* エンコーダノブ*1
* キースイッチ*6
* キーキャップ*6
* スイッチソケット*6
* WS2812Bテープ*1
* 510Ω抵抗*1
* 電子ワイヤ*4本以上
* シリコンゴム足*4  

<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5897.jpeg" width="50%" />  

> 左上　ミドルプレート  
> 右上　トッププレート  
> 左下　ボトムプレート  
> 右下　フレーム  
  
**必要な機材**
* PC
* USB type-Cケーブル
  
**必要な工具**
* ハンダゴテ
* ハンダ
* ニッパー  
* ペンチ
* 2mm六角レンチ又はラジオペンチ（ネジ締めに使用します）
  
**オプション（必要に応じてご用意ください）**  
* 紙やすり（基板のバリを取ります）  
* マスキングテープ（はんだ付けの補助に使用します）  
* キースイッチ・キャップ（お好みのものがある場合は交換してください）  
  
### STEP 1　ファームウェア書き込み
下記リンクよりファームウェアをダウンロードし分かりやすい場所に保存してください。  
<p><a href="https://github.com/falxala/cyborg_mini_6keys/raw/main/firmware/build/rp2040.rp2040.rpipico/cyborg_rp2040zero_mini_6key.ino.uf2" download="cyborg_rp2040zero_mini_6key.uf2">ファームウェアをダウンロード(.uf2)</a></p>  

RP2040を袋から取り出し、TYPE-CケーブルでPCと接続します。  
”RPI-RP2”という名前のドライブが追加されますので、ダウンロードした.uf2ファイルをドラッグアンドドロップでコピーします。  
(RPI-RP2が表示されない場合はRP2040のBOOTスイッチを押したまま再接続します。)  

<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/RPI.jpg" width="50%" />

接続が解除され、内蔵LEDが青緑色に点灯したら書き込み成功です。次の手順へ進んでください。  
  
### STEP 2 ハンダ付け  
ハンダ付けに順序はありませんが背の低いパーツから行うと簡単です。  
1. ミドルプレートの背面にキーソケットをハンダ付けします。
<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5875.jpeg" width="50%" />  

***

2. ミドルプレートの背面にRP2040をピンヘッダを介してハンダ付けします。裏表がありますので写真を参考にハンダ付けしてください。  
飛び出たピンヘッダをニッパーで切断します。 ハンダ付け後に切断すると応力がかかった状態になりクラックの原因となりますので再度ハンダゴテで加熱します。  
<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5889.jpeg" width="40%" /><img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5890.jpeg" width="40%" />  

***

3. 510Ω抵抗をハンダ付けします。
<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5892.jpeg" width="50%" />

***

4. ロータリーエンコーダをナットで基板に固定します（３本足が上となります）。  
このままでは足がボトムプレートに干渉するため足をペンチで折ります。また、足の長さが足りないため電子ワイヤで足を延長し接続します。 
<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5899.jpeg" width="50%" />  

***

5. WS2812Bテープにワイヤをハンダ付けし、フレームに貼り付けます。**（テープには方向があります！矢印の方向に信号が流れます。）**  
+5Vは赤色、Dinは緑、GNDは黒色のように色分けすると分かりやすいです。  
<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5884.jpeg" width="70%" />  
    
  
印字を目印に5V同士、GND同士、Din-8番ピン間を接続してください。  
**（5VとGNDを間違えると故障しますので注意してください。）**  
<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5900.jpeg" width="50%" />   

この状態でUSBケーブルでPCと接続し、LEDが光れば正しく接続されています。ハンダ付け完了です。  
  
### STEP 3 組み立て  
最後のステップです！  
下から順にボトムプレート、フレーム、ミドルプレート、スペーサー、トッププレートとなるようにボルトとナットで固定します。  
仕上げに、キースイッチ、キーキャップ、エンコーダノブ、シリコンゴム足を取り付けます。  
<img src="https://raw.githubusercontent.com/falxala/cyborg_mini_6keys/main/images/IMG_5901.jpeg" width="50%" />   
  
以上で完成です。お疲れ様でした！
  
基本機能は以下のページを  
[基本機能](https://github.com/falxala/cyborg_mini_6keys/wiki/Functions)  
  
キーのリマップについては以下のページをご参照ください。  
[キーのリマップ方法](https://github.com/falxala/cyborg_mini_6keys/wiki/Remap)

  

