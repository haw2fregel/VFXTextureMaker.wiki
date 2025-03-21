

|`Displacement_Noise`<br>Noiseでテクスチャを歪めます|![image](https://github.com/user-attachments/assets/f0d8ae31-15f2-4902-80bb-b2392cd55860)|
|---|---|

# 目次
[Noise](https://github.com/haw2fregel/VFXTextureMaker/wiki/Displacement_Noise#noise)

[UVDeform](https://github.com/haw2fregel/VFXTextureMaker/wiki/Displacement_Noise#uvdeform)

[Displacement](https://github.com/haw2fregel/VFXTextureMaker/wiki/Displacement_Noise#displacement)

# Noise

|`Noise`<br>Noiseを調整します||![image](https://github.com/user-attachments/assets/d496663e-2518-488f-a6b3-28a48e21accf)|
|---|---|---|
|操作例||![画面録画 2025-03-21 183519](https://github.com/user-attachments/assets/14999f39-d6b2-4cd4-9e16-46b3460190f4)|
|`Noise Type`<br>ノイズの生成方法を変更します<br>Distance Power：Pivotからの距離計算でShapeを生成します<br>Polygon：多角形頂点からの距離計算でShapeを生成します|ValueNoise<br>float2 tile = floor(p);<br>float4 hash = float4(0, 0, 0, 0);<br>float2 grid = float2(0, 0);<br>[unroll]<br>for (int y = 0; y < 2; y++)<br>{<br>    [unroll]<br>    for (int x = 0; x < 2; x++)<br>    {<br>        grid = tile + float2(x, y);<br>        grid = _NoiseSeamless ? modulo(grid, period) : grid;<br>        hash[x + 2 * y] = hash21(grid + _NoiseRandomSeed * period);<br>    }<br>}<br>float2 fade = frac(p);<br>fade = fade * fade * (3.0f - 2.0f * fade);<br>return lerp(lerp(hash[0], hash[1], fade.x), lerp(hash[2], hash[3], fade.x), fade.y);<br><br><br>PerlinNoise<br>float2 tile = floor(p);<br>float2 fade = frac(p);<br>float4 hash = float4(0, 0, 0, 0);<br>float2 grid = float2(0, 0);<br>[unroll]<br>for (int y = 0; y < 2; y++)<br>{<br>     [unroll]<br>    for (int x = 0; x < 2; x++)<br>     {<br>        grid = tile + float2(x, y);<br>        grid = _NoiseSeamless == 1 ? modulo(grid, period) : grid;<br>        hash[x + 2 * y] = gtable21(grid + _NoiseRandomSeed * period, fade - float2(x, y));<br>    }<br>}<br>fade = fade * fade * fade * (10.0 - 15.0 * fade + 6.0 * fade * fade);<br>return 0.5 * lerp(lerp(hash[0], hash[1], fade.x), lerp(hash[2], hash[3], fade.x), fade.y) + 0.5;<br><br>DistanceNoise<br>float2 tile = floor(p + 0.5);<br>float4 dist4 = float4(sumAbs(1.5 - abs(p - tile)).xxxx);<br>float2 grid = float2(0, 0);<br>float2 jglid = float2(0, 0);<br>float2 jitter = float2(0, 0);<br>[unroll]<br>for (int i = 0; i <= 4; i++)<br>{<br>    grid.y = tile.y + sign(fmod(i, 2.0) - 0.5) * ceil(i * 0.5);<br>     if (abs(grid.y - p.y) - 0.5 > dist4.y)<br>    {<br>         continue;<br>     }<br>     [unroll]<br>     for (int j = -2; j <= 2; j++)<br>   {<br>        grid.x = tile.x + j;<br>        jglid = _NoiseSeamless == 1 ? modulo(grid, period) : grid;<br>         jitter = hash22(jglid + _NoiseRandomSeed * period) - 0.5;<br>        dist4 = sort(dist4, lengthN(grid + jitter - p, _NoiseLengthPow));<br>    }<br>}<br>return dist4;<br><br>Voronoi<br>float2 tile = floor(p + 0.5);<br>float dist = sqrt(2.0);<br>float2 id = float2(0, 0);<br>float2 grid = float2(0, 0);<br>float2 glidj = float2(0, 0);<br>float2 jitter = float2(0, 0);<br>[unroll]<br>for (int i = 0; i <= 2; i++)<br>{<br>   grid.y = tile.y + sign(fmod(i, 2.0) - 0.5) * ceil(i * 0.5);<br>   if (abs(grid.y - p.y) - 0.5 > dist)<br>     {<br>        continue;<br>    }<br>    [unroll]<br>    for (int j = -1; j <= 1; j++)<br>   {<br>       grid.x = tile.x + j;<br>         glidj = _NoiseSeamless == 1 ? modulo(grid, period) : grid;<br>       jitter = hash22(glidj + _NoiseRandomSeed) - 0.5;<br>      dist = min(dist, lengthN(grid + jitter - p, _NoiseLengthPow));<br>        if (lengthN(grid + jitter - p, _NoiseLengthPow) <= dist)<br>        {<br>            dist = lengthN(grid + jitter - p, _NoiseLengthPow);<br>            id = glidj;<br>         }<br>    }<br>}<br>return id;|![image](https://github.com/user-attachments/assets/3938fd07-95ff-4e12-8639-5b0559b01372)|
|`Tile`<br>Noiseのグリッド数を変更します<br>数値が大きいほど細かなノイズになります||![image](https://github.com/user-attachments/assets/c30be6f8-411e-450e-b8a2-82fe9aea92e6)|
|`Offset`<br>位置をずらします||![image](https://github.com/user-attachments/assets/71674cc9-d2ed-43f3-9292-522a66968085)|
|`SelfWarp`<br>SelfWarpはノイズ自身でノイズを歪める機能です<br>このパラメータでは歪みの強さを調整します<br>後述する`Weight`の`y,z`が有効な場合に使用されます|warpNoise = Noise(uv)<br>result Noise(uv + warpNoise * SelfWarp)|![image](https://github.com/user-attachments/assets/64900321-59fc-4c2a-a486-51ec81d658a6)|
|`Warp Tile`<br>SelfWarpのTileを調整します|warpNoise = Noise(uv * Tile)<br>result Noise(uv + warpNoise)|![image](https://github.com/user-attachments/assets/c8145b4b-32d4-4f13-bfb4-100de60b47d2)|
|`Warp Offset`<br>SelfWarpの座標をずらします|warpNoise = Noise(uv + Offset)<br>result Noise(uv + warpNoise)|![image](https://github.com/user-attachments/assets/5afaaf02-a712-4ed5-a777-5f54fefeec49)|
|`Weight`<br>NoiseLayerでは4種類のノイズを生成しており、Weightの値に応じて合成します<br>-の値も入ります<br><br>X：加工なしのそのままノイズ<br>Y：SelfWarpNoise（湾曲には隣接ピクセルとの変化量を利用）<br>Z：SelfWarpNoise(Noise結果をそのまま湾曲に利用)<br>W：サイズ違いのノイズを複数合成したノイズ<br><br>同じノイズでもWeightのバランスを変えるだけで印象が大きくかわるので色々試してみてください<br><br>|float weight = abs(_NoiseWeight.x) + abs(_NoiseWeight.y) + abs(_NoiseWeight.z) + abs(_NoiseWeight.w);<br> float4 weight4 = _NoiseWeight / weight;<br>return noise1 * weight4.x + noise2 * weight4.y + noise3 * weight4.z + noise4 * weight4.w;|![image](https://github.com/user-attachments/assets/615e61f3-2e92-45dc-b3b6-8d0c8587574c)|
|`Seamless`<br>Onにするとテクスチャ端がループするようになります||![image](https://github.com/user-attachments/assets/b8ffe48a-4e53-4d5e-98d1-212db1f2494f)|
|`RandomSeed`<br>ランダム値を変更します||![image](https://github.com/user-attachments/assets/14e6b47d-a2ad-4dad-9937-885643cf106d)|
|`Length Pow`<br>DistanceNoise、Volonoi、VolonoiEdgeで利用します<br>距離計算の累乗値を変更することで形が変化します||![image](https://github.com/user-attachments/assets/588dfd2c-bb97-43f1-babc-d0f5513ff38c)|
|`Edge Size`<br>VolonoiEdgeで利用します<br>線の太さを調整します||![image](https://github.com/user-attachments/assets/2e695f0d-d8eb-49fe-8892-20d074fa1378)|



# UVDeform

|`UVDeform`<br>UVを変形します||![image](https://github.com/user-attachments/assets/a9edeb3c-42d4-46fc-8bac-9f6b16d0f597)|
|---|---|---|
|操作例||![画面録画 2025-03-21 184348](https://github.com/user-attachments/assets/5f941350-85de-43d9-86e6-885f3ff1f5fa)|
|`Pivot`<br>変形の原点を変更します<br>これ単体では変化はありません||![image](https://github.com/user-attachments/assets/4a321534-1153-4ffc-9744-22aee7b7f072)|
|`Tile`<br>UVのサイズを変更します|return (uv - _UVPivot) * _UVScale + _UVPivot;|![image](https://github.com/user-attachments/assets/d12cde3d-b0cf-465a-8657-2ffe3ccb2869)|
|`Rotate`<br>UVを回転します|float rotate = value * (3.1415926f / 180.0f);<br>float2 result = uv - center;<brfloat s = sin(rotate);<brfloat c = cos(rotate);<br>float2x2 rMatrix = float2x2(c, -s, s, c);<brrMatrix *= 0.5;<br>rMatrix += 0.5;<br>rMatrix = rMatrix * 2 - 1;<br>result.xy = mul(result.xy, rMatrix);<br>result += center;<br>return result;|![image](https://github.com/user-attachments/assets/b4b7f840-270e-4ce5-87e0-0d83f058ca82)|
|`Bend`<br>UVを傾けます<br>Pivotから遠いほどズレます|return uv + float2(abs(uv.y - _UVPivot.x) * _UVBend.x, abs(uv.x - _UVPivot.y) * _UVBend.y);|![image](https://github.com/user-attachments/assets/fbb71ef6-59bd-409e-bed0-0293f837c9d9)|
|`Polar`<br>極座標に変換します|float2 delta = uv - float2(0.5, 0.5)<br>delta.x = delta.x == 0 ? EPSILON : delta.x<br>delta.y = delta.y == 0 ? EPSILON : delta.y<br>float radius = lengthN(delta, 2) * 2<br>float angle = atan2(delta.x, delta.y) * (1.0 / 6.28) + 0.5<br>return _UVPolar == 0 ? uv : float2(radius, angle);|![image](https://github.com/user-attachments/assets/9ad03d1d-96a8-46ed-8e2a-da61a7accab8)|
|`Repeat`<br>UV0~1で繰り返すようになります|frac(uv)|![image](https://github.com/user-attachments/assets/df03e821-f0bd-4e97-90fc-d643d04850eb)|

# Displacement
|`Displacement`<br>テクスチャの変形量を調整します||![image](https://github.com/user-attachments/assets/e11f0b1b-4c73-4c2f-b9b8-6155c5b5a80b)|
|---|---|---|
|操作例||![画面録画 2025-03-21 184723](https://github.com/user-attachments/assets/2349550d-3d84-4ecc-95ad-8ec651664f3b)|
|`Channel`<br>通常はRチャンネルで横方向にGチャンネルに変形します<br>ここではチャンネルを入れ替えたり無効にすることができます||![image](https://github.com/user-attachments/assets/6b9ba613-0add-4581-916a-b9bf088fa209)|
|`Strength`<br>変形量を調整します||![image](https://github.com/user-attachments/assets/238cc573-4b66-4630-8d2d-fc4b51b4cfbb)|
|`Weight`<br>チャンネル別に強さを調整します<br>RGBで強さを変えることで色収差のような表現になります||![image](https://github.com/user-attachments/assets/c6c0ecef-e7af-4551-b726-0669c2bb465b)|
|`Repeat`<br>UV0~1からはみ出た際にループするようになります||![image](https://github.com/user-attachments/assets/eeaed714-f759-48ae-b859-24d1c5f74f9f)|


|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Displacement_NormalMap]]| [[Layer]] | [[Filter_Blur]] |