

|`Draw_TileAndOffset`<br>前Layerにランダムパラメータを持たせて大量配置します|![image](https://github.com/user-attachments/assets/015e2850-4979-45c0-900d-1f47e2632ee8)|
|---|---|

# 目次
[Opacity](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_TileAndOffset#opacity)

[TileAndOffset](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_TileAndOffset#tileandoffset)

# Opacity

|`Opacity`<br>前Layerとの合成方法を制御します||![image](https://github.com/user-attachments/assets/530ac92a-0882-4928-b6c8-88f3d1040dc4)|
|---|---|---|
|操作例||![画面録画 2025-03-21 180719](https://github.com/user-attachments/assets/cd15fb07-0f52-4786-b750-a4053cdcb692)|
|`Blend　Mode`<br>合成モードを変更します<br><br><br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`|![image](https://github.com/user-attachments/assets/bd14e01d-ccd8-4cb2-9489-1dcf6a4cdbb7)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します||![image](https://github.com/user-attachments/assets/f4d6c29e-62e1-4514-925a-bc97c05c7293)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|opacity *= drawColor.w|![image](https://github.com/user-attachments/assets/ca7d598b-426e-4362-9da4-7a489f6822ac)|
|`Power`<br>累乗計算します<br>`Draw^power`||![image](https://github.com/user-attachments/assets/f34dbd58-ceb5-4dfb-8fef-f8622825d802)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します||![image](https://github.com/user-attachments/assets/8764adbc-8100-4507-a533-2df9be01e8d4)|
|`OneMinus`<br>描画カラーを反転します|1 - Draw|![image](https://github.com/user-attachments/assets/8f02f9ca-5636-46d6-b259-62d404aafdb5)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>0.5以下はより暗く、0.5以上はより明るく|saturate((Draw- 0.5) * _Contrast + 0.5)|![image](https://github.com/user-attachments/assets/c3a154e5-9159-4d0c-9ab6-7bcadc06f778)|


# TileAndOffset

|`TileAndOffset`<br>テクスチャの配置を調整します||![image](https://github.com/user-attachments/assets/e40ac7c7-deed-4ad4-ad06-e580175c5d56)|
|---|---|---|
|操作例||![TileAndOffset (1)](https://github.com/user-attachments/assets/91be806b-1ff2-4dd9-ba15-3b092bf01a7f))
|`Count`<br>配置数を変更します||![image](https://github.com/user-attachments/assets/3cf6c83e-a9e0-427a-8569-acb9168a50ad))
|`Pos MinMax X`<br>X座標を調整します||![image](https://github.com/user-attachments/assets/568dc90f-2739-456a-83a8-426ce22341a5))
|`Pos MinMax Y`<br>Y座標を調整します||![image](https://github.com/user-attachments/assets/dcf44c8b-b5c4-4d2b-9826-37d3ea009ff8))
|`Scale MinMax`<br>スケールを調整します<br>縦横比は変わりません||![image](https://github.com/user-attachments/assets/357d90b2-2cea-444f-9e7b-2d543dd16942))
|`Scale MinMax X`<br>スケールXを調整します||![image](https://github.com/user-attachments/assets/b9f6e8b8-f0d9-4164-bc46-5be83afe6edf))
|`Scale MinMax Y`<br>スケールYを調整します||![image](https://github.com/user-attachments/assets/6bfb380e-80f4-4d68-934c-4296bdfef5ab))
|`Rotate MinMax`<br>角度を調整します||![image](https://github.com/user-attachments/assets/1dd4c08e-1c8e-4d6b-adcd-6f37c57e305e))
|`Opacity MinMax`<br>不透明度を調整します||![image](https://github.com/user-attachments/assets/3b9d4587-c7dc-44a9-996f-48ba37947861))
|`Random Seed`<br>ランダム値を変更します||![image](https://github.com/user-attachments/assets/b7bbb19d-b487-4bf7-b705-1703f3b1d9d6))
|`Blend Mode`<br>合成方法を変更します<br>Opacityのものと同様です||![image](https://github.com/user-attachments/assets/629f6f2d-8960-4b07-aad1-a9833853b874))
|`BackGround Colc`<br>配置前の背景色を変更します<br>Multipleなどは背景を白にしないと何も映りません||![image](https://github.com/user-attachments/assets/d25bb063-c401-4dd7-b3da-e8673150e96c))



|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Draw_Shape]]| [[Layer]] | [[Displacement_Displacement]] |


