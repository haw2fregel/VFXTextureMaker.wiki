

|`Draw_Texture`<br>任意のテクスチャを描画します|![image](https://github.com/user-attachments/assets/b7094a56-4ce0-4d1d-8af2-1273a8c1a338)|
|---|---|

# 目次
[Draw](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Texture#draw)　　

[Texture](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Texture#texture)　　

[UVDeform](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Texture#uvdeform)　　

[Opacity](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Texture#opacity)　　



# Draw


|`Draw`<br>描画カラーを制御します||![image](https://github.com/user-attachments/assets/fa5c4e42-85d0-4aed-aece-03cd6daba4f9)|
|---|---|---|
|操作例||![画面録画 2025-03-21 162508](https://github.com/user-attachments/assets/ff46c194-0379-490f-9b9b-5afc8afb2e85)|
|`Draw Color`<br>描画カラーを制御します|Draw *= DrawColor|![image](https://github.com/user-attachments/assets/c5298182-5770-4324-80d1-aa8e6ce0e728)|


# Texture

|`Texture`<br>描画Textureを変更します||![image](https://github.com/user-attachments/assets/84e66074-7c8b-4c97-9165-e255bca78ecb)|
|---|---|---|
|操作例||![画面録画 2025-03-21 162703](https://github.com/user-attachments/assets/2253a962-9b0f-4dc3-9c96-52e07dc6e66e)|
|`Texture`<br>Textureを変更します||![image](https://github.com/user-attachments/assets/ce25745d-a55e-4789-a81a-3b0cb60516dd)|
|`Filter　Mode`<br>描画フィルターを切り替えます<br>NonFilter：フィルターをかけずにそのまま描画します<br>Smooth Filter：ぼかしフィルターを掛けます||![image](https://github.com/user-attachments/assets/adad0c45-34ea-4deb-b692-e216539c7cc5)|

# UVDeform

|`UVDeform`<br>UVを変形します||![image](https://github.com/user-attachments/assets/614f9071-8f76-41a7-a137-b955e959d3cc)|
|---|---|---|
|操作例||![UVDeform](https://github.com/user-attachments/assets/c30e288c-b46d-4a7a-9e41-35a345c1f9ad)|
|`Pivot`<br>変形の原点を変更します<br>これ単体では変化はありません||![image](https://github.com/user-attachments/assets/b4cb6623-7e93-4a28-9da2-18d6b7cf7d36)|
|`Tile`<br>UVのサイズを変更します|return (uv - _UVPivot) * _UVScale + _UVPivot;|![image](https://github.com/user-attachments/assets/a79d5d66-d058-4bc7-8c81-f4121f7d5342)|
|`Rotate`<br>UVを回転します|float rotate = value * (3.1415926f / 180.0f);<br>float2 result = uv - center;<brfloat s = sin(rotate);<brfloat c = cos(rotate);<br>float2x2 rMatrix = float2x2(c, -s, s, c);<brrMatrix *= 0.5;<br>rMatrix += 0.5;<br>rMatrix = rMatrix * 2 - 1;<br>result.xy = mul(result.xy, rMatrix);<br>result += center;<br>return result;|![image](https://github.com/user-attachments/assets/5384cc3f-f1c9-47d5-b0eb-a27856b9f082)|
|`Bend`<br>UVを傾けます<br>Pivotから遠いほどズレます|return uv + float2(abs(uv.y - _UVPivot.x) * _UVBend.x, abs(uv.x - _UVPivot.y) * _UVBend.y);|![image](https://github.com/user-attachments/assets/d90eb2fe-cd95-4226-b092-f49f20868d7d)|
|`Polar`<br>極座標に変換します|float2 delta = uv - float2(0.5, 0.5)<br>delta.x = delta.x == 0 ? EPSILON : delta.x<br>delta.y = delta.y == 0 ? EPSILON : delta.y<br>float radius = lengthN(delta, 2) * 2<br>float angle = atan2(delta.x, delta.y) * (1.0 / 6.28) + 0.5<br>return _UVPolar == 0 ? uv : float2(radius, angle);|![image](https://github.com/user-attachments/assets/cf324e88-0f7e-4f62-8c4a-b8368c2c8dc2)|
|`Repeat`<br>UV0~1で繰り返すようになります|frac(uv)|![image](https://github.com/user-attachments/assets/b95f9101-58fa-4d02-be6f-47fdce5164bc)|

# Opacity

|`Opacity`<br>前Layerとの合成方法を制御します||![image](https://github.com/user-attachments/assets/0ff96cb1-3568-48ae-a391-5c692fe3900e)|
|---|---|---|
|操作例||![画面録画 2025-03-21 164006](https://github.com/user-attachments/assets/012accba-95c5-4dec-9ccb-7ecbc40ac5cd)|
|`Blend　Mode`<br>合成モードを変更します<br><br><br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`|![image](https://github.com/user-attachments/assets/24b5e880-0a47-4b14-be51-3dea34c002b3)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します||![image](https://github.com/user-attachments/assets/831f9564-1a33-4c9a-aaa0-3d80074bb231)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|opacity *= drawColor.w|![image](https://github.com/user-attachments/assets/d761f4b7-c434-4fc2-a5c4-030af0e5e4f9)|
|`Power`<br>累乗計算します<br>`Draw^power`||![image](https://github.com/user-attachments/assets/43c01d0f-f9ed-460c-a327-d5a9a54fbc2d)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します||![image](https://github.com/user-attachments/assets/05577567-c7c7-44c1-9fa6-f0f89981f6ba)|
|`OneMinus`<br>描画カラーを反転します|1 - Draw|![image](https://github.com/user-attachments/assets/63dff17b-1261-4da8-9521-14f99392c931)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>0.5以下はより暗く、0.5以上はより明るく|saturate((Draw- 0.5) * _Contrast + 0.5)|![image](https://github.com/user-attachments/assets/57ecbd5e-c9cc-4380-81ba-5dc8b28f5f1a)|


|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Draw_Draw]]| [[Layer]] | [[Draw_Noise]] |