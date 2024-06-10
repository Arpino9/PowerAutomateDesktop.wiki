# RecognizeImage：画像認識

## 該当テキストファイル
<a href="https://github.com/Arpino9/PowerAutomateDesktop/blob/main/FetchExcelSheetNames/Main.txt">Main</a>

## 概要
<p>画像ファイルを認識し、文字列を抽出します。抽出された文字列はExcelブックに書き出されます(保存はされません)。<br>
Excelのシート名は読み込んだ画像のファイル名になります。</p>

<p>ここではTesseractエンジンを使った例を紹介します。Tesseractエンジンがない場合は以下からインストールしてください。<br>
<a href="https://www.teijitaisya.com/pad-ocr-tesseract/">https://www.teijitaisya.com/pad-ocr-tesseract/</a></p>

<p>画像ファイルの指定は「ファイルの選択ダイアログを表示」のファイル フィルターから可能です。</p>

![image](https://github.com/Arpino9/Power-Automate-Desktop/assets/77906739/9fd02752-c093-4c35-98f9-9e9a92bdbaa0)


## 全体フロー
### Main
![image](https://github.com/Arpino9/Power-Automate-Desktop/assets/77906739/fc00d8aa-94e8-483e-ba46-2cce78dd9edf)
![image](https://github.com/Arpino9/Power-Automate-Desktop/assets/77906739/180b3eff-ae07-472e-a122-2512026065e8)
