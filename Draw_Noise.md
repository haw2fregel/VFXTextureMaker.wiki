
|`Draw_Noise`<br>ノイズを描画します|![image](https://github.com/user-attachments/assets/2b7d0939-6332-4023-99d0-939d9217698d)|
|---|---|

# 目次
[Draw](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Noise#draw)

[Noise](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Noise#noise)

[UVDeform](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Noise#uvdeform)

[Opacity](https://github.com/haw2fregel/VFXTextureMaker/wiki/Draw_Noise#opacity)


# Draw
|`Draw`<br>描画カラーを制御します||![image](https://github.com/user-attachments/assets/75d06534-453b-4f3e-a647-8c37b1f31dee)|
|---|---|---|
|操作例||![画面録画 2025-03-21 164349](https://github.com/user-attachments/assets/dd83263f-e243-46d7-975a-7a318d2fced6)|
|`Draw Color`<br>描画カラーを制御します|Draw *= DrawColor|![image](https://github.com/user-attachments/assets/5ab86d96-c6ce-478c-adee-357294a0b01b)|


# Noise

|`Noise`<br>Noise形状を調整します||![image](https://github.com/user-attachments/assets/0289d912-18cb-442e-ab58-dfa2f9eebfbe)|
|---|---|---|
|操作例||![画面録画 2025-03-21 163220](https://github.com/user-attachments/assets/ba31bf6d-555c-4d3b-9725-e521fbb28a16)|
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

|`UVDeform`<br>UVを変形します||![image](https://github.com/user-attachments/assets/1ce591c9-853c-4686-b6bb-d526e2231df6)|
|---|---|---|
|操作例||![画面録画 2025-03-21 165052](https://github.com/user-attachments/assets/033e0bb2-8a74-4880-bf19-dc3c7896d622)|
|`Pivot`<br>変形の原点を変更します<br>これ単体では変化はありません|||
|`Tile`<br>UVのサイズを変更します|return (uv - _UVPivot) * _UVScale + _UVPivot;|![image](https://github.com/user-attachments/assets/63d41ce7-a9a3-4cc8-8366-19421f5a4818)|
|`Rotate`<br>UVを回転します|float rotate = value * (3.1415926f / 180.0f);<br>float2 result = uv - center;<brfloat s = sin(rotate);<brfloat c = cos(rotate);<br>float2x2 rMatrix = float2x2(c, -s, s, c);<brrMatrix *= 0.5;<br>rMatrix += 0.5;<br>rMatrix = rMatrix * 2 - 1;<br>result.xy = mul(result.xy, rMatrix);<br>result += center;<br>return result;|![image](https://github.com/user-attachments/assets/56e9f847-19e3-4146-b26d-8a3c16b78e83)|
|`Bend`<br>UVを傾けます<br>Pivotから遠いほどズレます|return uv + float2(abs(uv.y - _UVPivot.x) * _UVBend.x, abs(uv.x - _UVPivot.y) * _UVBend.y);|![image](https://github.com/user-attachments/assets/d5f5433c-7486-465d-ab5b-fc89cbea24df)|
|`Polar`<br>極座標に変換します|float2 delta = uv - float2(0.5, 0.5)<br>delta.x = delta.x == 0 ? EPSILON : delta.x<br>delta.y = delta.y == 0 ? EPSILON : delta.y<br>float radius = lengthN(delta, 2) * 2<br>float angle = atan2(delta.x, delta.y) * (1.0 / 6.28) + 0.5<br>return _UVPolar == 0 ? uv : float2(radius, angle);|![image](https://github.com/user-attachments/assets/2dccfeeb-bf01-448c-975e-0c4d99c8137c)|
|`Repeat`<br>UV0~1で繰り返すようになります|frac(uv)|![image](https://github.com/user-attachments/assets/affdd8e3-ec99-43ff-8a88-99d3c03306a6)|

# Opacity

|`Opacity`<br>前Layerとの合成方法を制御します||![image](https://github.com/user-attachments/assets/61341151-9c1b-474f-b7ce-99dc7ad5efce)|
|---|---|---|
|操作例||![画面録画 2025-03-21 165846](https://github.com/user-attachments/assets/ef5c8351-9b0e-4299-8cfa-514589c6b5e5)|
|`Blend　Mode`<br>合成モードを変更します<br><br><br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`|![image](https://github.com/user-attachments/assets/3f7391bd-de30-4b7e-8eab-4f460920ade4)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します||![image](https://github.com/user-attachments/assets/33638241-2f05-4b4c-8c18-d07769ed9fe8)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|opacity *= drawColor.w|![image](https://github.com/user-attachments/assets/f51b0ea9-9637-4295-89da-e7f54e2771c9)|
|`Power`<br>累乗計算します<br>`Draw^power`||![image](https://github.com/user-attachments/assets/a5f66153-affb-4f0c-924b-a327c9de24d4)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します||![image](https://github.com/user-attachments/assets/04b94f00-2314-42d8-9e4e-a9aae3632662)|
|`OneMinus`<br>描画カラーを反転します|1 - Draw|![image](https://github.com/user-attachments/assets/c2218c4b-0f9f-469e-9f0a-64d9ba11e0b1)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>0.5以下はより暗く、0.5以上はより明るく|saturate((Draw- 0.5) * _Contrast + 0.5)|![image](https://github.com/user-attachments/assets/4d6fc716-3884-406f-9a89-a9fea61f6177)|

|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Draw_Texture]]| [[Layer]] | [[Draw_Shape]] |