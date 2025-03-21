

|`Filter_GradationSample`<br>グラデーションを再サンプルします|![image](https://github.com/user-attachments/assets/92f51d13-4d11-4e8a-9931-826c8d1a4943)|
|---|---|

# 目次

[Gradation](https://github.com/haw2fregel/VFXTextureMaker/wiki/Filter_GradationSample#gradation)

[UVDeform](https://github.com/haw2fregel/VFXTextureMaker/wiki/Filter_GradationSample#uvdeform)

[Opacity](https://github.com/haw2fregel/VFXTextureMaker/wiki/Filter_GradationSample#opacity)

# Gradation


|`Gradation`<br>グラデーションを制御します||![image](https://github.com/user-attachments/assets/cf16afc8-9437-4f79-819b-2a2388751206)|
|---|---|---|
|操作例||![GradationSample](https://github.com/user-attachments/assets/67e6c377-3b79-4b6e-9023-339b653732e4)|
|`Reference`<br>グラデーションの参照情報を変更します<br><br>前Layerの色を利用<br>`R,G,B,A,Luminance`<br><br>UVを利用<br>`U,V`||![image](https://github.com/user-attachments/assets/90c49292-bc33-40e2-9324-1c43afee31c0)|
|`Gradation`<br>グラデーションを調整します||![image](https://github.com/user-attachments/assets/a74958a3-9241-4595-a1a0-cfe649c842ff)|


# UVDeform

|`UVDeform`<br>UVを変形します<br><br>**※ReferenceにUVを利用してる場合のみ**||![image](https://github.com/user-attachments/assets/255c997f-fc96-4d46-b192-ce0dff50ef27)|
|---|---|---|
|操作例||![画面録画 2025-03-21 185437](https://github.com/user-attachments/assets/7a93d3ed-4404-42c5-bedd-dc25ddafde32)|
|`Pivot`<br>変形の原点を変更します<br>これ単体では変化はありません||![image](https://github.com/user-attachments/assets/36b726eb-c367-48c6-98f5-89ef9b2bb455)|
|`Tile`<br>UVのサイズを変更します|return (uv - _UVPivot) * _UVScale + _UVPivot;|![image](https://github.com/user-attachments/assets/38e9257d-09b1-426b-94cd-9be044985c4d)|
|`Rotate`<br>UVを回転します|float rotate = value * (3.1415926f / 180.0f);<br>float2 result = uv - center;<brfloat s = sin(rotate);<brfloat c = cos(rotate);<br>float2x2 rMatrix = float2x2(c, -s, s, c);<brrMatrix *= 0.5;<br>rMatrix += 0.5;<br>rMatrix = rMatrix * 2 - 1;<br>result.xy = mul(result.xy, rMatrix);<br>result += center;<br>return result;|![image](https://github.com/user-attachments/assets/eeb33178-b531-40bb-a895-c63a06f71cb4)|
|`Bend`<br>UVを傾けます<br>Pivotから遠いほどズレます|return uv + float2(abs(uv.y - _UVPivot.x) * _UVBend.x, abs(uv.x - _UVPivot.y) * _UVBend.y);|![image](https://github.com/user-attachments/assets/968762a6-18e6-4a64-9c69-c23cde59e9cf)|
|`Polar`<br>極座標に変換します|float2 delta = uv - float2(0.5, 0.5)<br>delta.x = delta.x == 0 ? EPSILON : delta.x<br>delta.y = delta.y == 0 ? EPSILON : delta.y<br>float radius = lengthN(delta, 2) * 2<br>float angle = atan2(delta.x, delta.y) * (1.0 / 6.28) + 0.5<br>return _UVPolar == 0 ? uv : float2(radius, angle);|![image](https://github.com/user-attachments/assets/ed25ba12-a745-42d3-b51f-e0bc6e6bf214)|
|`Repeat`<br>UV0~1で繰り返すようになります|frac(uv)|![image](https://github.com/user-attachments/assets/8ecf81fb-b1b8-44a9-bab5-c4cd366b55fd)|


# Opacity

|`Opacity`<br>前Layerとの合成方法を制御します||![image](https://github.com/user-attachments/assets/370d76a1-aeec-4d34-b95a-7fa127fbb24d)|
|---|---|---|
|操作例||![画面録画 2025-03-21 191739](https://github.com/user-attachments/assets/7eae7bd4-ec27-4e91-9d62-7d00b05d5e80)｜
|`Blend　Mode`<br>合成モードを変更します<br><br><br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`|![image](https://github.com/user-attachments/assets/44aa1946-4ed3-4d9b-8372-52a47e516617)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します||![image](https://github.com/user-attachments/assets/bd7d05da-c0c7-4c7b-9420-6e1eb2d8bc54)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|opacity *= drawColor.w|![image](https://github.com/user-attachments/assets/c1d974e0-77f6-409d-b664-40364035de88)|
|`Power`<br>累乗計算します<br>`Draw^power`||![image](https://github.com/user-attachments/assets/a78ecf88-6b70-4111-ae9c-158373ed9ec5)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します||![image](https://github.com/user-attachments/assets/ae460a8a-75d9-4dc9-9c31-b1c57dac4b4c)|
|`OneMinus`<br>描画カラーを反転します|1 - Draw|![image](https://github.com/user-attachments/assets/0d78dbd3-dfbe-4ef0-9e68-d6de8428eaf9)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>0.5以下はより暗く、0.5以上はより明るく|saturate((Draw- 0.5) * _Contrast + 0.5)|![image](https://github.com/user-attachments/assets/a2d0b13e-9514-4fae-ae9c-b5fbd5a65450)|

|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Filter_Blur]]| [[Layer]] | [[Filter_Glow]] |