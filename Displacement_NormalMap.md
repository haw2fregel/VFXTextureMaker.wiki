

|`Displacement_NormalMap`<br>任意のTextureで前Layerを歪めます<br>NormalMap推奨です<br>TextureのRチャンネルとGチャンネルをそのまま変形に利用します|![image](https://github.com/user-attachments/assets/821e2280-2dfa-4e76-b6b6-d84c7eae051f)|
|---|---|

# 目次

[Texture](https://github.com/haw2fregel/VFXTextureMaker/wiki/Displacement_NormalMap#texture)

[UVDeform](https://github.com/haw2fregel/VFXTextureMaker/wiki/Displacement_NormalMap#uvdeform)

[Displacement](https://github.com/haw2fregel/VFXTextureMaker/wiki/Displacement_NormalMap#displacement)

# Texture

|`Texture`<br>Textureを変更します||![image](https://github.com/user-attachments/assets/940dacba-638e-43f0-9380-1d76dae5b830)|
|---|---|---|
|操作例||![画面録画 2025-03-21 183124](https://github.com/user-attachments/assets/0cd6da1e-1df7-40cc-b87d-d4f1a605a66a)|
|`Texture`<br>Textureを変更します||![image](https://github.com/user-attachments/assets/36828d51-8bfd-435d-aa8e-b97fad1b9c33)|
|`Filter　Mode`<br>描画フィルターを切り替えます<br>NonFilter：フィルターをかけずにそのまま描画します<br>Smooth Filter：ぼかしフィルターを掛けます||![image](https://github.com/user-attachments/assets/8621e67f-cf28-4e07-bcc7-dd97b777929c)|

# UVDeform

|`UVDeform`<br>UVを変形します||![image](https://github.com/user-attachments/assets/6a6b2b3d-99a1-473b-9422-8bc376a29acf)|
|---|---|---|
|操作例||![画面録画 2025-03-21 182304](https://github.com/user-attachments/assets/2fa2b778-473e-4538-930a-08cdd2472c06)|
|`Pivot`<br>変形の原点を変更します<br>これ単体では変化はありません||![image](https://github.com/user-attachments/assets/dc1ab81e-e4be-4cec-bc09-84e21d29aea8)|
|`Tile`<br>UVのサイズを変更します|return (uv - _UVPivot) * _UVScale + _UVPivot;|![image](https://github.com/user-attachments/assets/717a4f27-817f-4574-9f6c-e3f1e72d01c0)|
|`Rotate`<br>UVを回転します|float rotate = value * (3.1415926f / 180.0f);<br>float2 result = uv - center;<brfloat s = sin(rotate);<brfloat c = cos(rotate);<br>float2x2 rMatrix = float2x2(c, -s, s, c);<brrMatrix *= 0.5;<br>rMatrix += 0.5;<br>rMatrix = rMatrix * 2 - 1;<br>result.xy = mul(result.xy, rMatrix);<br>result += center;<br>return result;|![image](https://github.com/user-attachments/assets/96e0d9ff-0378-4a1d-94b8-9557be5f624d)|
|`Bend`<br>UVを傾けます<br>Pivotから遠いほどズレます|return uv + float2(abs(uv.y - _UVPivot.x) * _UVBend.x, abs(uv.x - _UVPivot.y) * _UVBend.y);|![image](https://github.com/user-attachments/assets/f121f5e0-80c0-4924-a348-bc34c82cdebd)|
|`Polar`<br>極座標に変換します|float2 delta = uv - float2(0.5, 0.5)<br>delta.x = delta.x == 0 ? EPSILON : delta.x<br>delta.y = delta.y == 0 ? EPSILON : delta.y<br>float radius = lengthN(delta, 2) * 2<br>float angle = atan2(delta.x, delta.y) * (1.0 / 6.28) + 0.5<br>return _UVPolar == 0 ? uv : float2(radius, angle);|![image](https://github.com/user-attachments/assets/9f8f843b-a636-474c-b1f4-c40a9c9e5c40)|
|`Repeat`<br>UV0~1で繰り返すようになります|frac(uv)|![image](https://github.com/user-attachments/assets/73ae1c21-b44b-4bac-a47c-a399ac1fb058)|

# Displacement
|`Displacement`<br>テクスチャの変形量を調整します||![image](https://github.com/user-attachments/assets/77fb0666-81fb-4d16-8e00-b55f9e67ab38)|
|---|---|---|
|操作例||![画面録画 2025-03-21 182652](https://github.com/user-attachments/assets/7f2c0b15-19e6-4f3f-8e33-4ff97c93442d)|
|`Channel`<br>通常はRチャンネルで横方向にGチャンネルに変形します<br>ここではチャンネルを入れ替えたり無効にすることができます||![image](https://github.com/user-attachments/assets/b18381eb-b6a5-4808-9cab-05b73a50ba51)|
|`Strength`<br>変形量を調整します||![image](https://github.com/user-attachments/assets/0c485173-0b6b-446f-96da-ad1b6086d119)|
|`Weight`<br>チャンネル別に強さを調整します<br>RGBで強さを変えることで色収差のような表現になります||![image](https://github.com/user-attachments/assets/538548c6-c496-4d48-86f4-c6806c947e02)|
|`Repeat`<br>UV0~1からはみ出た際にループするようになります||![image](https://github.com/user-attachments/assets/9fd60a60-ba7f-4dc2-bf65-cf213c19f8e3)|


|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Displacement_Texture]]| [[Layer]] | [[Displacement_Noise]] |