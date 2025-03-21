

|`Displacement_Noise`<br>Noiseでテクスチャを歪めます|![image](https://github.com/user-attachments/assets/f0d8ae31-15f2-4902-80bb-b2392cd55860)|
|---|---|

# Noise

|`Noise`<br>Noiseを調整します||![image](https://github.com/user-attachments/assets/e4e84bb4-d10f-46bf-b839-259804c55a2b)|
|---|---|---|
|操作例||![画面録画 2025-03-21 163220](https://github.com/user-attachments/assets/273feb36-2717-40cf-ac7c-49e13407329a)|
|`Noise Type`<br>ノイズの生成方法を変更します<br>Distance Power：Pivotからの距離計算でShapeを生成します<br>Polygon：多角形頂点からの距離計算でShapeを生成します|ValueNoise<br>float2 tile = floor(p);<br>float4 hash = float4(0, 0, 0, 0);<br>float2 grid = float2(0, 0);<br>[unroll]<br>for (int y = 0; y < 2; y++)<br>{<br>    [unroll]<br>    for (int x = 0; x < 2; x++)<br>    {<br>        grid = tile + float2(x, y);<br>        grid = _NoiseSeamless ? modulo(grid, period) : grid;<br>        hash[x + 2 * y] = hash21(grid + _NoiseRandomSeed * period);<br>    }<br>}<br>float2 fade = frac(p);<br>fade = fade * fade * (3.0f - 2.0f * fade);<br>return lerp(lerp(hash[0], hash[1], fade.x), lerp(hash[2], hash[3], fade.x), fade.y);<br><br><br>PerlinNoise<br>float2 tile = floor(p);<br>float2 fade = frac(p);<br>float4 hash = float4(0, 0, 0, 0);<br>float2 grid = float2(0, 0);<br>[unroll]<br>for (int y = 0; y < 2; y++)<br>{<br>     [unroll]<br>    for (int x = 0; x < 2; x++)<br>     {<br>        grid = tile + float2(x, y);<br>        grid = _NoiseSeamless == 1 ? modulo(grid, period) : grid;<br>        hash[x + 2 * y] = gtable21(grid + _NoiseRandomSeed * period, fade - float2(x, y));<br>    }<br>}<br>fade = fade * fade * fade * (10.0 - 15.0 * fade + 6.0 * fade * fade);<br>return 0.5 * lerp(lerp(hash[0], hash[1], fade.x), lerp(hash[2], hash[3], fade.x), fade.y) + 0.5;<br><br>DistanceNoise<br>float2 tile = floor(p + 0.5);<br>float4 dist4 = float4(sumAbs(1.5 - abs(p - tile)).xxxx);<br>float2 grid = float2(0, 0);<br>float2 jglid = float2(0, 0);<br>float2 jitter = float2(0, 0);<br>[unroll]<br>for (int i = 0; i <= 4; i++)<br>{<br>    grid.y = tile.y + sign(fmod(i, 2.0) - 0.5) * ceil(i * 0.5);<br>     if (abs(grid.y - p.y) - 0.5 > dist4.y)<br>    {<br>         continue;<br>     }<br>     [unroll]<br>     for (int j = -2; j <= 2; j++)<br>   {<br>        grid.x = tile.x + j;<br>        jglid = _NoiseSeamless == 1 ? modulo(grid, period) : grid;<br>         jitter = hash22(jglid + _NoiseRandomSeed * period) - 0.5;<br>        dist4 = sort(dist4, lengthN(grid + jitter - p, _NoiseLengthPow));<br>    }<br>}<br>return dist4;<br><br>Voronoi<br>float2 tile = floor(p + 0.5);<br>float dist = sqrt(2.0);<br>float2 id = float2(0, 0);<br>float2 grid = float2(0, 0);<br>float2 glidj = float2(0, 0);<br>float2 jitter = float2(0, 0);<br>[unroll]<br>for (int i = 0; i <= 2; i++)<br>{<br>   grid.y = tile.y + sign(fmod(i, 2.0) - 0.5) * ceil(i * 0.5);<br>   if (abs(grid.y - p.y) - 0.5 > dist)<br>     {<br>        continue;<br>    }<br>    [unroll]<br>    for (int j = -1; j <= 1; j++)<br>   {<br>       grid.x = tile.x + j;<br>         glidj = _NoiseSeamless == 1 ? modulo(grid, period) : grid;<br>       jitter = hash22(glidj + _NoiseRandomSeed) - 0.5;<br>      dist = min(dist, lengthN(grid + jitter - p, _NoiseLengthPow));<br>        if (lengthN(grid + jitter - p, _NoiseLengthPow) <= dist)<br>        {<br>            dist = lengthN(grid + jitter - p, _NoiseLengthPow);<br>            id = glidj;<br>         }<br>    }<br>}<br>return id;|![image](https://github.com/user-attachments/assets/079b6a38-329a-43de-b960-8592c4f26585)|
|`Tile`<br>Noiseのグリッド数を変更します<br>数値が大きいほど細かなノイズになります||![image](https://github.com/user-attachments/assets/b3c9f3a7-9ccf-48fb-845d-f97cff428a3d)|
|`Offset`<br>位置をずらします||![image](https://github.com/user-attachments/assets/1cfff22c-4dab-44cd-8792-b27f121e7989)|
|`SelfWarp`<br>SelfWarpはノイズ自身でノイズを歪める機能です<br>このパラメータでは歪みの強さを調整します<br>後述する`Weight`の`y,z`が有効な場合に使用されます|warpNoise = Noise(uv)<br>result Noise(uv + warpNoise * SelfWarp)|![image](https://github.com/user-attachments/assets/6c78ba91-e67c-407a-aeff-48890993988e)|
|`Warp Tile`<br>SelfWarpのTileを調整します|warpNoise = Noise(uv * Tile)<br>result Noise(uv + warpNoise)|![image](https://github.com/user-attachments/assets/672e7c52-2303-4abd-87dc-01327dbe74c3)|
|`Warp Offset`<br>SelfWarpの座標をずらします|warpNoise = Noise(uv + Offset)<br>result Noise(uv + warpNoise)|![image](https://github.com/user-attachments/assets/3f02d92f-1906-4a23-a0d0-d2d850013a8e)|
|`Weight`<br>NoiseLayerでは4種類のノイズを生成しており、Weightの値に応じて合成します<br>-の値も入ります<br><br>X：加工なしのそのままノイズ<br>Y：SelfWarpNoise（湾曲には隣接ピクセルとの変化量を利用）<br>Z：SelfWarpNoise(Noise結果をそのまま湾曲に利用)<br>W：サイズ違いのノイズを複数合成したノイズ<br><br>同じノイズでもWeightのバランスを変えるだけで印象が大きくかわるので色々試してみてください<br><br>|float weight = abs(_NoiseWeight.x) + abs(_NoiseWeight.y) + abs(_NoiseWeight.z) + abs(_NoiseWeight.w);<br> float4 weight4 = _NoiseWeight / weight;<br>return noise1 * weight4.x + noise2 * weight4.y + noise3 * weight4.z + noise4 * weight4.w;|![image](https://github.com/user-attachments/assets/7f161a6d-6f30-4b7e-a021-f8fb3b1b489e)|
|`Seamless`<br>Onにするとテクスチャ端がループするようになります||![image](https://github.com/user-attachments/assets/c8688df8-c02a-43ec-ad05-6a7f03d2ac56)|
|`RandomSeed`<br>ランダム値を変更します||![image](https://github.com/user-attachments/assets/1bff9cba-ea88-4d76-8ace-c55a76df9a59)|
|`Length Pow`<br>DistanceNoise、Volonoi、VolonoiEdgeで利用します<br>距離計算の累乗値を変更することで形が変化します||![image](https://github.com/user-attachments/assets/fb685e45-4373-49b2-9b87-ced903b6b93a)|
|`Edge Size`<br>VolonoiEdgeで利用します<br>線の太さを調整します||![image](https://github.com/user-attachments/assets/dee68271-ce3b-4bd7-a194-c70ed0b167b5)|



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
|[[Displacement_NormalMap]]| [[Layer]] | [[Filter_Blur]] |