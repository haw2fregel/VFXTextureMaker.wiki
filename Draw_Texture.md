

|`Draw_Texture`<br>任意のテクスチャを描画します|![image](https://github.com/user-attachments/assets/b7094a56-4ce0-4d1d-8af2-1273a8c1a338)|
|---|---|

# Draw


|`Draw`<br>描画カラーを制御します|![image](https://github.com/user-attachments/assets/fa5c4e42-85d0-4aed-aece-03cd6daba4f9)|
|---|---|
|操作例|![DrawColor](https://github.com/user-attachments/assets/146e6c91-b641-4f2e-98eb-56eaebef1bb4)|
|`Draw Color`<br>描画カラーを制御します|![image](https://github.com/user-attachments/assets/c5298182-5770-4324-80d1-aa8e6ce0e728)|


# Texture

|`Draw`<br>描画カラーを制御します|![image](https://github.com/user-attachments/assets/fa5c4e42-85d0-4aed-aece-03cd6daba4f9)|
|---|---|
|操作例|![DrawColor](https://github.com/user-attachments/assets/146e6c91-b641-4f2e-98eb-56eaebef1bb4)|
|`Draw Color`<br>描画カラーを制御します|![image](https://github.com/user-attachments/assets/c5298182-5770-4324-80d1-aa8e6ce0e728)|

# UVDeform

# Opacity

|`Opacity`<br>前Layerとの合成方法を制御します|![image](https://github.com/user-attachments/assets/f6ba9340-074b-4890-9436-ee9881c34749)|
|---|---|
|操作例|![Draw_Opacity](https://github.com/user-attachments/assets/0970a1c8-88d6-4671-9048-70558d9f5d4b)
|`Blend　Mode`<br>合成モードを変更します<br><br>Overrite：`BG * (1-opacity) + Draw * opacity`<br>Add：`BG + Draw * Opacity`<br>Subrtuct：`BG - Draw * Opacity`<br>Multiple：`BG * (1-opacity) + BG * Draw * opacity`<br>Divid：`BG * (1-opacity) + BG / Draw * opacity`<br>Max：`BG * (1-opacity) + max(BG ,Draw)* opacity`<br>Min：`BG * (1-opacity) + min(BG ,Draw)* opacity`<br>Screen：※1<br>`BG * (1-opacity) + (1-(1-BG)*(1-Draw))* opacity`<br>Overlay:※2　<br>`screen = (1-(1-BG)*(1-Draw))`<br>`multiple = 2.0 * BG * Draw`<br>`overlay = multiple * (1-step(BG,0.5)) + screen * step(BG,0.5)`<br>`BG * (1-opacity) + overlay * opacity`<br>Difference：※3<br>`BG * (1-opacity) + abs(Draw - BG) + opacity`<br><br>※1：乗算の逆バージョンのイメージ<br>背景が暗いほど描画色が明るく反映されます<br><br>※2：ScreenとMultipleの合わせ技<br>背景が暗い場所は乗算、明るい場所はスクリーン<br>コントラストが強くなります<br>白黒背景にOverlayを重ねると明暗を維持して色味を反映できます<br><br>※3：背景と描画色の差分出力します|![image](https://github.com/user-attachments/assets/24b5e880-0a47-4b14-be51-3dea34c002b3)|
|`Draw Channel`<br>描画時に利用するチャンネルを切り替えます<br>R：赤<br>G：緑<br>B：青<br>A：アルファ<br>Luminance：明るさ<br>1：描画カラーを無視して1で描画します<br>0：描画カラーを無視して0で描画します<br>None：描画カラーを無視して背景色のままになります<br><br>特定チャンネルのみを描画したり、チャンネルを入れ替えたい場合に利用します|![image](https://github.com/user-attachments/assets/831f9564-1a33-4c9a-aaa0-3d80074bb231)|
|`Opacity`<br>合成割合を調整します<br>BlendModeに合わせた計算に利用されます|![image](https://github.com/user-attachments/assets/d761f4b7-c434-4fc2-a5c4-030af0e5e4f9)|
|`Power`<br>累乗計算します<br>`Draw^power`|![image](https://github.com/user-attachments/assets/43c01d0f-f9ed-460c-a327-d5a9a54fbc2d)|
|`Multiply Alpha`<br>opacityに対して描画カラーのアルファを乗算します|![image](https://github.com/user-attachments/assets/05577567-c7c7-44c1-9fa6-f0f89981f6ba)|
|`OneMinus`<br>描画カラーを反転します|![image](https://github.com/user-attachments/assets/63dff17b-1261-4da8-9521-14f99392c931)|
|`Contrast`<br>描画カラーのコントラストを調整します<br>`(Draw-0.5) * contrast + 0.5`<br>0.5以下はより暗く、0.5以上はより明るく|![image](https://github.com/user-attachments/assets/57ecbd5e-c9cc-4380-81ba-5dc8b28f5f1a)|