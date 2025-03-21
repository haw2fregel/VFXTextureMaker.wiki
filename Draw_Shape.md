
|`Draw_Shape`<br>シェイプを描画します|![image](https://github.com/user-attachments/assets/eaee809b-8be4-4cf5-94c6-e142c618f21b)|
|---|---|

# Draw
|`Draw`<br>描画カラーを制御します||![image](https://github.com/user-attachments/assets/fa5c4e42-85d0-4aed-aece-03cd6daba4f9)|
|---|---|---|
|操作例||![DrawColor](https://github.com/user-attachments/assets/146e6c91-b641-4f2e-98eb-56eaebef1bb4)|
|`Draw Color`<br>描画カラーを制御します|Draw *= DrawColor|![image](https://github.com/user-attachments/assets/c5298182-5770-4324-80d1-aa8e6ce0e728)|


# Shape

|`Shape`<br>Shape形状を調整します||![image](https://github.com/user-attachments/assets/bb0b58e2-6a51-4057-b4a2-70b9101e3f81)|
|---|---|---|
|操作例||![DrawColor](https://github.com/user-attachments/assets/146e6c91-b641-4f2e-98eb-56eaebef1bb4)|
|`Shape Type`<br>Shapeの生成方法を変更します<br>Distance Power：Pivotからの距離計算でShapeを生成します<br>Polygon：多角形頂点からの距離計算でShapeを生成します|Distance Power<br>float dist = lengthN(uv - _ShapeCenter, _ShapeDistancePower) * 2;<br>dist = saturate(dist);<br> int samplePoint = (int) (dist * 511);<br>samplePoint = clamp(samplePoint, 0, 511);<br>float drawColor1 = _ShapeCurveArray[samplePoint];<br>float drawColor2 = _ShapeCurveArray[min(511, samplePoint + 1)];<br>float drawColor = lerp(drawColor1, drawColor2, frac(dist * 511));<br>return drawColor;<br><br>Polygon<br>p -= _ShapeCenter;<br> p.x = p.x == 0 ? EPSILON : p.x;<br>p.y = p.y == 0 ? EPSILON : p.y;<br>float arctan2 = atan2(p.x, p.y) + PI;<br>float r = PI * 2.0 / float(_PolygonCount);<br>float dist = cos(floor(0.5 + arctan2 / r) * r - arctan2) * max(length(p) - _PolygonBump, EPSILON) / (1.0 - _PolygonBump);<br>int samplePoint = (int) (dist * 511);<br>samplePoint = clamp(samplePoint, 0, 511);<br>float drawColor1 = _ShapeCurveArray[samplePoint];<br>float drawColor2 = _ShapeCurveArray[min(511, samplePoint + 1)];<br>float drawColor = lerp(drawColor1, drawColor2, frac(dist * 511));<br>return drawColor;|![image](https://github.com/user-attachments/assets/1859aa0c-70b8-4d86-acf0-a003777a5c73)|
|`Curve`<br>Curveを利用してShapeのグラデーションを調整します||![image](https://github.com/user-attachments/assets/fffed315-0560-41e2-956d-35443cc5ba96)|
|`Center`<br>Shapeの中心点を変更します||![image](https://github.com/user-attachments/assets/0e426935-9a95-4415-b689-7f906809f9b6)|
|`Power`<br>距離計算の累乗値を変更します<br>Shapeの形状が変わります|float2 tmp = pow(abs(p) + 0.0001, Power);<br>return pow(tmp.x + tmp.y, 1.0 / Power);|![image](https://github.com/user-attachments/assets/986504bf-3ec4-4152-b3a6-907cd652ea5d)|
|`Polygon Count`<br>多角形Shapeの角数を変更します||![image](https://github.com/user-attachments/assets/b7c4856e-d5c3-472e-9dc3-2e12dee7dc65)|
|`Bump`<br>Shapeの膨張度合を調整します<br>+にすると膨らみ、-にすると凹んでいきます||![image](https://github.com/user-attachments/assets/32fb256f-a86a-4c6d-beef-e10c32076778)|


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

|`Opacity`<br>前Layerとの合成方法を制御します||![image](https://github.com/user-attachments/assets/f6ba9340-074b-4890-9436-ee9881c34749)|
|---|---|---|
|操作例||![Draw_Opacity](https://github.com/user-attachments/assets/0970a1c8-88d6-4671-9048-70558d9f5d4b)
|`Blend　Mode`<br>合成モードを変更します<br><br><br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`|![image](https://github.com/user-attachments/assets/24b5e880-0a47-4b14-be51-3dea34c002b3)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します||![image](https://github.com/user-attachments/assets/831f9564-1a33-4c9a-aaa0-3d80074bb231)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|opacity *= drawColor.w|![image](https://github.com/user-attachments/assets/d761f4b7-c434-4fc2-a5c4-030af0e5e4f9)|
|`Power`<br>累乗計算します<br>`Draw^power`||![image](https://github.com/user-attachments/assets/43c01d0f-f9ed-460c-a327-d5a9a54fbc2d)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します||![image](https://github.com/user-attachments/assets/05577567-c7c7-44c1-9fa6-f0f89981f6ba)|
|`OneMinus`<br>描画カラーを反転します|1 - Draw|![image](https://github.com/user-attachments/assets/63dff17b-1261-4da8-9521-14f99392c931)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>0.5以下はより暗く、0.5以上はより明るく|saturate((Draw- 0.5) * _Contrast + 0.5)|![image](https://github.com/user-attachments/assets/57ecbd5e-c9cc-4380-81ba-5dc8b28f5f1a)|


|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Draw_Noise]]| [[Layer]] | [[Draw_TileAndOffset]] |