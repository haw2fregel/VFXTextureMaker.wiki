
|`Draw_Shape`<br>シェイプを描画します|![image](https://github.com/user-attachments/assets/eaee809b-8be4-4cf5-94c6-e142c618f21b)|
|---|---|

# 目次
[Draw](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Shape#draw)

[Shape](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Shape#shape)

[UVDeform](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Shape#uvdeform)

[Opacity](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Shape#opacity)


# Draw
|`Draw`<br>描画カラーを制御します||![image](https://github.com/user-attachments/assets/46b897c6-c4e3-4565-acaf-bb8e91ed68a6)|
|---|---|---|
|操作例||![画面録画 2025-03-21 175041](https://github.com/user-attachments/assets/f3d5e617-d97a-4046-b7cd-f1458bc921ea)|
|`Draw Color`<br>描画カラーを制御します|Draw *= DrawColor|![image](https://github.com/user-attachments/assets/af4ee3f0-c4c9-4da0-a2c3-f0bec0c6c036)|


# Shape

|`Shape`<br>Shape形状を調整します||![image](https://github.com/user-attachments/assets/bb0b58e2-6a51-4057-b4a2-70b9101e3f81)|
|---|---|---|
|操作例||![画面録画 2025-03-21 180406](https://github.com/user-attachments/assets/f935d4f7-0538-486f-891e-e23635c31665)|
|`Shape Type`<br>Shapeの生成方法を変更します<br>Distance Power：Pivotからの距離計算でShapeを生成します<br>Polygon：多角形頂点からの距離計算でShapeを生成します|Distance Power<br>float dist = lengthN(uv - _ShapeCenter, _ShapeDistancePower) * 2;<br>dist = saturate(dist);<br> int samplePoint = (int) (dist * 511);<br>samplePoint = clamp(samplePoint, 0, 511);<br>float drawColor1 = _ShapeCurveArray[samplePoint];<br>float drawColor2 = _ShapeCurveArray[min(511, samplePoint + 1)];<br>float drawColor = lerp(drawColor1, drawColor2, frac(dist * 511));<br>return drawColor;<br><br>Polygon<br>p -= _ShapeCenter;<br> p.x = p.x == 0 ? EPSILON : p.x;<br>p.y = p.y == 0 ? EPSILON : p.y;<br>float arctan2 = atan2(p.x, p.y) + PI;<br>float r = PI * 2.0 / float(_PolygonCount);<br>float dist = cos(floor(0.5 + arctan2 / r) * r - arctan2) * max(length(p) - _PolygonBump, EPSILON) / (1.0 - _PolygonBump);<br>int samplePoint = (int) (dist * 511);<br>samplePoint = clamp(samplePoint, 0, 511);<br>float drawColor1 = _ShapeCurveArray[samplePoint];<br>float drawColor2 = _ShapeCurveArray[min(511, samplePoint + 1)];<br>float drawColor = lerp(drawColor1, drawColor2, frac(dist * 511));<br>return drawColor;|![image](https://github.com/user-attachments/assets/1859aa0c-70b8-4d86-acf0-a003777a5c73)|
|`Curve`<br>Curveを利用してShapeのグラデーションを調整します||![image](https://github.com/user-attachments/assets/fffed315-0560-41e2-956d-35443cc5ba96)|
|`Center`<br>Shapeの中心点を変更します||![image](https://github.com/user-attachments/assets/0e426935-9a95-4415-b689-7f906809f9b6)|
|`Power`<br>距離計算の累乗値を変更します<br>Shapeの形状が変わります|float2 tmp = pow(abs(p) + 0.0001, Power);<br>return pow(tmp.x + tmp.y, 1.0 / Power);|![image](https://github.com/user-attachments/assets/986504bf-3ec4-4152-b3a6-907cd652ea5d)|
|`Polygon Count`<br>多角形Shapeの角数を変更します||![image](https://github.com/user-attachments/assets/b7c4856e-d5c3-472e-9dc3-2e12dee7dc65)|
|`Bump`<br>Shapeの膨張度合を調整します<br>+にすると膨らみ、-にすると凹んでいきます||![image](https://github.com/user-attachments/assets/32fb256f-a86a-4c6d-beef-e10c32076778)|


# UVDeform

|`UVDeform`<br>UVを変形します||![image](https://github.com/user-attachments/assets/7094dbf0-acbc-44fe-975d-b4fac36f8cf8)|
|---|---|---|
|操作例||![画面録画 2025-03-21 175416](https://github.com/user-attachments/assets/cd611c32-c0f4-4e80-95d8-d3600334e25e)|
|`Pivot`<br>変形の原点を変更します<br>これ単体では変化はありません||![image](https://github.com/user-attachments/assets/b4cb6623-7e93-4a28-9da2-18d6b7cf7d36)|
|`Tile`<br>UVのサイズを変更します|return (uv - _UVPivot) * _UVScale + _UVPivot;|![image](https://github.com/user-attachments/assets/6daf9bb6-73cd-41ef-b75c-d6e4fb36f766)|
|`Rotate`<br>UVを回転します|float rotate = value * (3.1415926f / 180.0f);<br>float2 result = uv - center;<brfloat s = sin(rotate);<brfloat c = cos(rotate);<br>float2x2 rMatrix = float2x2(c, -s, s, c);<brrMatrix *= 0.5;<br>rMatrix += 0.5;<br>rMatrix = rMatrix * 2 - 1;<br>result.xy = mul(result.xy, rMatrix);<br>result += center;<br>return result;|![image](https://github.com/user-attachments/assets/3f7fac29-c8cb-426d-82a2-703b3ce277ed)|
|`Bend`<br>UVを傾けます<br>Pivotから遠いほどズレます|return uv + float2(abs(uv.y - _UVPivot.x) * _UVBend.x, abs(uv.x - _UVPivot.y) * _UVBend.y);|![image](https://github.com/user-attachments/assets/896bc30a-6c24-4292-b987-455619084f47)|
|`Polar`<br>極座標に変換します|float2 delta = uv - float2(0.5, 0.5)<br>delta.x = delta.x == 0 ? EPSILON : delta.x<br>delta.y = delta.y == 0 ? EPSILON : delta.y<br>float radius = lengthN(delta, 2) * 2<br>float angle = atan2(delta.x, delta.y) * (1.0 / 6.28) + 0.5<br>return _UVPolar == 0 ? uv : float2(radius, angle);|![image](https://github.com/user-attachments/assets/8d1fe69e-534a-44f3-bbe6-d173d0cca78a)|
|`Repeat`<br>UV0~1で繰り返すようになります|frac(uv)|![image](https://github.com/user-attachments/assets/7637e91a-4778-454e-84d0-172b32da1d39)|

# Opacity

|`Opacity`<br>前Layerとの合成方法を制御します||![image](https://github.com/user-attachments/assets/015a443c-583c-4f78-a34f-1be87178be9d)|
|---|---|---|
|操作例||![画面録画 2025-03-21 180004](https://github.com/user-attachments/assets/dd64aae0-c5ef-43da-bdbc-9f2f18c89083)|
|`Blend　Mode`<br>合成モードを変更します<br><br><br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`|![image](https://github.com/user-attachments/assets/24b6984b-9577-47ed-ace6-b427542ffdbd)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します||![image](https://github.com/user-attachments/assets/b8ce99d9-3751-4b19-bc24-d423db7fabb5)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|opacity *= drawColor.w|![image](https://github.com/user-attachments/assets/5742f556-8858-4f13-9194-4c4cabcdc578)|
|`Power`<br>累乗計算します<br>`Draw^power`||![image](https://github.com/user-attachments/assets/c0fc0152-8ec7-4439-ab39-89a37ea6ee9b)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します||![image](https://github.com/user-attachments/assets/50f2266a-77a5-4663-962b-d943eb66a744)|
|`OneMinus`<br>描画カラーを反転します|1 - Draw|![image](https://github.com/user-attachments/assets/1ce5cf24-8e9d-4046-b2cf-a21e1f9b9572)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>0.5以下はより暗く、0.5以上はより明るく|saturate((Draw- 0.5) * _Contrast + 0.5)|![image](https://github.com/user-attachments/assets/76ce65c6-3892-4a33-9c9d-0f8afe409b80)|


|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Draw_Noise]]| [[Layer]] | [[Draw_TileAndOffset]] |