
|`Filter_Glow`<br>発光を追加します|![image](https://github.com/user-attachments/assets/3ae9efc4-b118-4693-b799-bdf6e622347b)|
|---|---|

# 目次
[Glow](https://github.com/haw2fregel/VFXTextureMaker/wiki/Filter_Glow#glow)

[Opacity](https://github.com/haw2fregel/VFXTextureMaker/wiki/Filter_Glow#opacity)

# Glow

|`Glow`<br>発光のパラメータを制御します||![image](https://github.com/user-attachments/assets/c3bea8c5-d3aa-493a-ab89-ca7373c34778)|
|---|---|---|
|操作例||![Glow](https://github.com/user-attachments/assets/8699a1fb-eb60-406c-81cc-2151443d84d4)|
|`Iteration`<br>発光のサンプル数を調整します||![image](https://github.com/user-attachments/assets/582c6629-a131-4632-8de4-6612c27868ac)|
|`Size`<br>発光のサイズを調整します||![image](https://github.com/user-attachments/assets/6617f57f-d35e-46b4-b835-05fd77c26492)|
|`Threshold`<br>発光の閾値を調整します||![image](https://github.com/user-attachments/assets/e18d471e-3ef9-466b-972a-2814f34891b1)|
|`Smooth`<br>閾値からの減衰範囲を調整します||![image](https://github.com/user-attachments/assets/4c7b33af-1c01-4ea2-a9bf-fb95b354a4ee)|
|`Intensity`<br>光彩の強さを調整します||![image](https://github.com/user-attachments/assets/42e09774-c66c-4010-8889-84347d88e4b3)|
|`Color`<br>色を調整します||![image](https://github.com/user-attachments/assets/840cd8af-a6cb-450d-96e6-43b415897cb8)|


# Opacity

|`Opacity`<br>前Layerとの合成方法を制御します||![image](https://github.com/user-attachments/assets/1d4b7d2e-a2c2-49e2-beee-268aca038b4c)|
|---|---|---|
|操作例||![画面録画 2025-03-21 192245](https://github.com/user-attachments/assets/250fb846-fcc9-457d-b067-d5fd5cf6a80a)|
|`Blend　Mode`<br>合成モードを変更します<br><br><br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`|![image](https://github.com/user-attachments/assets/a2962fc8-f041-4dd3-be9b-fcf9416ce595)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します||![image](https://github.com/user-attachments/assets/cacd431e-ea09-4930-ac7a-1adc71eddbec)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|opacity *= drawColor.w|![image](https://github.com/user-attachments/assets/faa0c5b1-40ca-42b0-847d-f821b20e1da9)|
|`Power`<br>累乗計算します<br>`Draw^power`||![image](https://github.com/user-attachments/assets/79232687-bd86-4cc0-9b93-df5b48e1973b)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します||![image](https://github.com/user-attachments/assets/78b8c33c-a92d-446b-9ab4-cbf4e43703f1)|
|`OneMinus`<br>描画カラーを反転します|1 - Draw|![image](https://github.com/user-attachments/assets/4a6508cd-66a2-46e9-a283-c2f60eb0af49)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>0.5以下はより暗く、0.5以上はより明るく|saturate((Draw- 0.5) * _Contrast + 0.5)|![image](https://github.com/user-attachments/assets/7cfcdfcc-708b-46c6-a783-06626d2942ed)|


|<img width=400/>|<img width=400/>|<img width=400/>|
|:---:|:---:|:---:|
|[[Filter_GradationSample]]| [[Layer]] | [[Filter_ColorBalance]] |