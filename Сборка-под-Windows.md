# Шаги по сборке
* Шаг 1 - Установка Tesseract OCR
https://tesseract-ocr.github.io/tessdoc/Downloads.html
* Шаг 2 - Установка необходимых python библиотек (PIL, pytesseract, PyQt5)  
Pillow 8.2.0 (https://pypi.org/project/Pillow/)  
Pytesseract 0.3.7 (https://pypi.org/project/pytesseract/)  
PyQt5 5.12.2 (https://pypi.org/project/PyQt5/)   
```
pip install pil  
pip install pytesseract  
pip install PyQt5
```
* Шаг 3 - Установка pyinstaller для сборки исполняемого файла .exe  
``` python
pip install pyinstaller
```
* Шаг 4 - Запустить команду для сборки файла .exe в директории проекта  
pyinstaller -F main.py

