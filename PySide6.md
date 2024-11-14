# PySide6-sovellus
Qt-yhtiö julkaisee Qt-sovellusten luontia varten PySide-kirjastoa. Sen avulla alunperin C++ ympäristöön tarkoitetut käyttöliittymäkomponentit saadaan toimimaan Python sovelluksessa. Käyttöliittymä voidaan luoda puhtaasti koodaamalla tai siten, että käyttöliittymä piirretään QtDesigner tai QtCreator ohjelman avulla. Ohjelmat tuottavat XML-pohjaisia käyttöliittynmän kuvaustietoja. Microsoftin vastine tähän työhön on **XAML**, jota käsiteltiin WPF-sovellusten yhteydessä.

## Käyttöliittymätiedostot
Sovellus voi käyttää käyttöliittymätiedostoa käyttöliittymän piirtämiseen tai käyttöliittymätiedosto voidaan kääntää Python-koodiksi, jossa elementit ovat suoraan käytettävissä ja suurin osa IntelliSense-ohjeista on ohjelmoijan käytettävissä.

Seuraavassa esimerkissä on yksinkertainen käyttöliittymän `.ui`-kuvaustiedoston alku:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>MainWindow</class>
 <widget class="QMainWindow" name="MainWindow">
  <property name="geometry">
   <rect>
    <x>0</x>
    <y>0</y>
    <width>800</width>
    <height>600</height>
   </rect>
  </property>
  <property name="windowTitle">
   <string>MainWindow</string>
  </property>
  <widget class="QWidget" name="centralwidget">
   <widget class="QLineEdit" name="lineEdit">
```

Käyttöliittymä koostuu ikkunoista, joiden sisällä on ns. vimpaimia (widget). Koodissa on määritelty sovelluksen pääikkuna (MainWindow) ja sen sisällä oleva tekstiruutu. Ot:ssa niitä kutsutaan QLineEdit-elementeiksi. Elementille on annettu nimeksi `lineEdit`.

Käyttöliittymätiedoston avulla voidaan luoda sovellus seuraavan koodin avulla:

```python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# ================================================

# KIRJASTON JA MODUULIEN LATAUKSET
# --------------------------------
import os # Tarvitaan mm. hakemistopolkujen käsittelyyn
import sys # Tarvitaan sovelluksen argumenttien käsittelyyn
from PySide6 import QtCore, QtGui, QtWidgets # Tärkeimmät Qt:n moduulit
from PySide6.QtUiTools import QUiLoader # Tarvitaan käyttöliittymätiedoson lataamiseen


# KÄYTTÖLIITTYMÄN LUOMINEN
# ------------------------

# Luodaan käyttöliittymätiedoston lataajaobjekti QUiLoader-luokasta
loader = QUiLoader()

# Määritellään sovellusobjekti
app = QtWidgets.QApplication(sys.argv)

# Luodaan pääikkunan objekti ui-tiedoston perusteela, pääikkunalla ei ole isäntäobjektia
window = loader.load('mainWindow.ui', None)

# Asetetaan pääikkunan nimi
window.setWindowTitle('TÄMÄ ON PÄÄIKKUNA')

# Luodaan osoitin (pointer), joka viittaa käyttöliittymän elementtiin label
label = window.findChild(QtWidgets.QLabel, 'label')

# Muutetaan label-elementin sisältö
label.setText('Muutettu tekstiä')

# Luodaan osoitin sovelluksen tilariville
statusBar = window.findChild(QtWidgets.QStatusBar, 'statusbar')

# Kirjoitetaan teksti tilariville ja pidetään se näkyvissä koko ajan (1)
statusBar.showMessage('Kaikki hyvin', -1)


# Määritellään ikkuna näkyväksi, oletuksena kaikki ikkunat ovat piilotettuja
window.show()

# Ajetaan sovellus, tämä luo tapahtumankäsittelijän (event loop)
# Python 2 sovelluksessa komento on aoo.exec_(), tuettu edelleen
app.exec()
```

> :warning: Jos VisualStudio Codessa on koodin analysointi käytössä, esim. tietotyyppitarkastusten takia, edellinen koodi merkitään virheelliseksi. Kun se on pois käytöstä, koodi toimii. Jos tarkistus halutaan pitää käytössä on tarkistettava, että osoitin palauttaa muun, kuin tyhjän arvon. Seuraavassa koodikatkelmassa tarkistus on päällä. Asetus löytyy: `Extensions-Pylance-Manage-Python>Analysis: TypeCheckingMode`

```python
# Luodaan osoitin (pointer), joka viittaa käyttöliittymän elementtiin label
label = window.findChild(QtWidgets.QLabel, 'label')

# Tarkistetaan, että elementti on olemassa
if label != None:

    # Muutetaan label-elementin sisältö
    label.setText('Muutettu tekstiä')
```

## Python-tiedostoksi käännetty käyttöliittymä
Joskus on helpompaa käsitellä käyttöliittymäelementtejä suoraan Python-objekteina. Käyttöliittymätiedosto konvertoidaan komennolla `pyside6-uic mainWindow.ui -o ui_MainWindow.py`. Konvertoidun tiedoston alku näyttää seuraavalta:

```python
# Form generated from reading UI file 'mainWindow.ui'
# ==================================================

# Tarvittavat kirjastot, tulevat automaattisesti ei käytetyt poistettu
from PySide6.QtCore import (QCoreApplication, QMetaObject, QRect,)
from PySide6.QtWidgets import (QLabel, QLineEdit, QMenuBar, QPushButton, QStatusBar, QWidget)

# Luokka, josta luodaan varsinaisen ohjelman pääikkuna
class Ui_MainWindow(object):
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(800, 600)
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")
        self.lineEdit = QLineEdit(self.centralwidget)
        self.lineEdit.setObjectName(u"lineEdit")
        self.lineEdit.setGeometry(QRect(40, 30, 113, 20))
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(50, 90, 47, 13))
        self.pushButton = QPushButton(self.centralwidget)
        self.pushButton.setObjectName(u"pushButton")
        self.pushButton.setGeometry(QRect(200, 30, 75, 23))
        MainWindow.setCentralWidget(self.centralwidget)
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")
        self.menubar.setGeometry(QRect(0, 0, 800, 21))
        MainWindow.setMenuBar(self.menubar)
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)

        self.retranslateUi(MainWindow)

        QMetaObject.connectSlotsByName(MainWindow)

    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"TextLabel", None))
        self.pushButton.setText(QCoreApplication.translate("MainWindow", u"PushButton", None))
```

Koodissa määritellään elementtien tyypit ja nimet sekä sijainti ja koko käyttöliittymässä. Tulevassa ikkunaobjektissa. Esim. ` self.pushButton.setGeometry(QRect(200, 30, 75, 23))` määrittelee painikkeen sijainnin: vasemman yläkulman koordinaatit ikkunassa ovat x: 160 px, Y: 20 px, leveys 75 px ja korkeus 23 px. Määritykset tallentuvat luokkaan, jossa metodi `setupUi`, joka mahdollistaa elementtien käsittelyn. Varsinainen pääohjelma perii tämän luokan ja kutsuu `setupUi`-metodia.

Varsinaisessa pääohjelmassa luodaan ikkunaolio. Sen tekemiseen tehdään uusi luokka, joka perii sekä `QMainWindow` että edellisen koodin `Ui_MainWindow` luokat. Tämän luokan kontruktori kutsuu sitten `setupUi`-metodia. Pääohjelma luo sovelluksen `QApplication`-luokasta. Ikkuna on muistettava tehdä näkyväksi, koska Qt:ssa ikkunat ovat oletuksena piilotettuja (hidden). Koodi päätyy tapahtumankäsittelijän (event/loop)

```python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNNETYSTÄ KÄYTTÖLIITTYMÄTIEDOSTOSTA (mainwindow.ui.py)
# =====================================================

# KIRJASTON JA MODUULIEN LATAUKSET
# --------------------------------
import os # Polkumääritykset
import sys # Käynnistysargumentit

from PySide6 import QtWidgets # Qt-vimpaimet
from MainWindow import Ui_MainWindow # Käännetyn käyttöliittymän luokka

# Määritellään luokka, joka perii QMainWindow- ja Ui_MainWindow-luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""

    # Määritellään olionmuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()

        # Kutsutaan käyttöliittymän muodostusmetodia setupUi
        self.setupUi(self)

# Luodaan sovellus ja käynnistetään se
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

app.exec()
```

Seuraavassa esimerkissä on kokonainen Pythoniksi käännetty käyttöliittymä, jossa on signal-slot-rakenne ja tyylimääritys sekä lisättyjä kommentteja:

```python

# -*- coding: utf-8 -*-

################################################################################
## Form generated from reading UI file 'mainWindow.ui'
##
## Created by: Qt User Interface Compiler version 6.8.0
##
## WARNING! All changes made in this file will be lost when recompiling UI file!
################################################################################

from PySide6.QtCore import (QCoreApplication, QDate, QDateTime, QLocale,
    QMetaObject, QObject, QPoint, QRect,
    QSize, QTime, QUrl, Qt)
from PySide6.QtGui import (QBrush, QColor, QConicalGradient, QCursor,
    QFont, QFontDatabase, QGradient, QIcon,
    QImage, QKeySequence, QLinearGradient, QPainter,
    QPalette, QPixmap, QRadialGradient, QTransform)
from PySide6.QtWidgets import (QApplication, QLabel, QLineEdit, QMainWindow,
    QMenuBar, QPushButton, QSizePolicy, QStatusBar,
    QWidget)

class Ui_MainWindow(object):

    # Luodaan pääikkuna
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(800, 600)

        # Määritellään päävimpain, jonka sisälle muut vimpaimet sijoitetaan
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")

        # Määritellään käyttöliittymäelementit päävimpaimen sisälle
        self.lineEdit = QLineEdit(self.centralwidget)
        self.lineEdit.setObjectName(u"lineEdit")
        self.lineEdit.setGeometry(QRect(40, 30, 113, 20))
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(50, 90, 47, 13))
        self.pushButton = QPushButton(self.centralwidget)
        self.pushButton.setObjectName(u"pushButton")
        self.pushButton.setGeometry(QRect(180, 30, 75, 23))
        self.pushButton_2 = QPushButton(self.centralwidget)
        self.pushButton_2.setObjectName(u"pushButton_2")
        self.pushButton_2.setGeometry(QRect(270, 30, 75, 23))

        # Tehdään oletusfontista poikkeava fonttiasetus
        font = QFont()
        font.setFamilies([u"MV Boli"])
        font.setPointSize(10)
        font.setBold(False)

        # Käytetään fonttiasetusta painikkeessa
        self.pushButton_2.setFont(font)

        # Määritellään painikkeen tyyliasetukset
        self.pushButton_2.setStyleSheet(u"background-color: rgb(185, 80, 49);\n"
"background-color: rgb(185, 93, 65);")
        
        # Asetataan pääikkunan sisälle
        MainWindow.setCentralWidget(self.centralwidget)

        # Määritellään valikko- ja tilarivit
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")

        # Luodaan tyhjä valikkorivi
        self.menubar.setGeometry(QRect(0, 0, 800, 21))
        MainWindow.setMenuBar(self.menubar)

        # Luodaan tilarivi
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)

        # Kutsutaan metodia, joka muodostaa 8 bittiset elementtien nimet
        self.retranslateUi(MainWindow)

        # Määritellään signaali, joka annetaan, kun tekstikenttää "lineEdit" muokataan
        self.lineEdit.textChanged.connect(self.label.setText)

        QMetaObject.connectSlotsByName(MainWindow)

    # Metodi elementtien nimien muuttamiseksi Unicode -> UTF 8
    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"TextLabel", None))
        self.pushButton.setText(QCoreApplication.translate("MainWindow", u"PushButton", None))
        self.pushButton_2.setText(QCoreApplication.translate("MainWindow", u"Tulosta", None))

```

### Koodin suojaaminen ylikirjoittamiselta
Kun käytetään Python-koodiksi käännettyjä `.ui`-tiedostoja vaarana on se, että oma koodi tulee ylikirjoitetuksi aina käyttöliittymää päivitettäessä. VisualStudio Code -laajennus `Qt for Python` luo uuden python-käyttöliittymän, kun `.ui`-tiedosto tallennetaan QtDesignerissa. Laajennus nimeää käännetyn tiedoston `ui.py`-päätteellä. Tästä syystä oma koodi ja automaattisesti luotu koodi kannattaa eriyttää. Seuraavassa esimerkissä näin on tehty määrittelemällä pääikkunan luokalle ominaisuus `ui`, jonka sisällä on käännetyn käyttöliittymän  elementit ja valmiit toiminnot:

```python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNNETYSTÄ KÄYTTÖLIITTYMÄTIEDOSTOSTA (mainWindow_ui.py)
# =====================================================

# KIRJASTON JA MODUULIEN LATAUKSET
# --------------------------------
import os # Polkumääritykset
import sys # Käynnistysargumentit

from PySide6 import QtWidgets # Qt-vimpaimet
from mainWindow_ui import Ui_MainWindow # Käännetyn käyttöliittymän luokka

# Määritellään luokka, joka perii QMainWindow- ja Ui_MainWindow-luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""

    # Määritellään olionmuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()


        # Luodaan käyttöliittymä konvertoidun tiedoston perusteella MainWindow ui-ominaisuudeksi. Tämä suojaa lopun MainWindow-olion ylikirjoituksella
        self.ui = Ui_MainWindow()

        # Kutsutaan käyttöliittymän muodostusmetodia setupUi
        self.ui.setupUi(self)

        # OHJELMOIDUT SIGNAALIT
        # ---------------------

        # Kun Tulosa painiketta on klikattu, kutsutaan updatePrintedLabel-metodia
        self.ui.TulostaPushButton_2.clicked.connect(self.updatePrintedLabel)
    
    
    # OHJELMOIDUT SLOTIT
    # ------------------

    # Muutetaan tulostettuLabel:n sisältö: teksti ja väri
    def updatePrintedLabel(self):
        self.ui.tulostettuLabel.setText('Tulostettu')
        self.ui.tulostettuLabel.setStyleSheet(u"color: rgb(0, 255, 0);")


# Luodaan sovellus ja käynnistetään se
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

app.exec()
```