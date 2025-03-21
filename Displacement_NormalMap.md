

|`Displacement_NormalMap`<br>任意のTextureで前Layerを歪めます<br>NormalMap推奨です<br>TextureのRチャンネルとGチャンネルをそのまま変形に利用します|![image](https://github.com/user-attachments/assets/821e2280-2dfa-4e76-b6b6-d84c7eae051f)|
|---|---|

# Draw


|`Draw`<br>描画カラーを制御します||![image](https://github.com/user-attachments/assets/fa5c4e42-85d0-4aed-aece-03cd6daba4f9)|
|---|---|---|
|操作例||![DrawColor](https://github.com/user-attachments/assets/146e6c91-b641-4f2e-98eb-56eaebef1bb4)|
|`Draw Color`<br>描画カラーを制御します|Draw *= DrawColor|![image](https://github.com/user-attachments/assets/c5298182-5770-4324-80d1-aa8e6ce0e728)|


# Texture

|`Texture`<br>描画Textureを変更します||![image](https://github.com/user-attachments/assets/84e66074-7c8b-4c97-9165-e255bca78ecb)|
|---|---|---|
|操作例||![画面録画 2025-03-21 162703](https://github.com/user-attachments/assets/88777718-d1ee-45c7-8b01-c6daf29093f7)|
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

# Displacement
|`Displacement`<br>テクスチャの変形量を調整します||![image](https://github.com/user-attachments/assets/8a5437ee-c1d1-44f9-ab1f-ad567bea4f29)|
|---|---|---|
|操作例||![Displacement](https://github.com/user-attachments/assets/eba289e4-3b6e-4ba9-9d97-228580baa750)|
|`Channel`<br>通常はRチャンネルで横方向にGチャンネルに変形します<br>ここではチャンネルを入れ替えたり無効にすることができます||![image](https://github.com/user-attachments/assets/6405537b-5127-478f-83a9-ec7944740c49)|
|`Strength`<br>変形量を調整します||![image](https://github.com/user-attachments/assets/93976009-c94c-4d06-ac5f-db80daea6bc0)|
|`Weight`<br>チャンネル別に強さを調整します<br>RGBで強さを変えることで色収差のような表現になります||![image](https://github.com/user-attachments/assets/ddc04a9f-0077-40ae-b377-e7f6a249070b)|
|`Repeat`<br>UV0~1からはみ出た際にループするようになります||![image](https://github.com/user-attachments/assets/bcdec78e-77ed-4659-b31e-640afd382aa4)|


|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Displacement_Texture]]| [[Layer]] | [[Displacement_Noise]] |