## QT USB порт
https://github.com/tytouf/libusb-cdc-example/blob/master/cdc_example.c
https://falsinsoft.blogspot.ru/2015/02/asynchronous-bulk-transfer-using-libusb.html

### Графики QtCharts в Qt
http://blablacode.ru/programmirovanie/590

### Готовые проекты
http://hugo.pereira.free.fr/software/index.php?page=software&full=1

## QT5 TUTORIAL 
http://www.bogotobogo.com/Qt/Qt5_QtXML_QDomDocument_QDomElement.php

### Настройка Git и Qt Creator для работы с GitHub в Windows
http://magtuxdev.blogspot.ru/2013/08/git-qt-creator-github-windows.html#a4

### HOWTO Cross-compile QT5 auf einem Olimex A20
http://wapel.de/?p=190

### Qt Set Up On Cubieboard
http://docs.cubieboard.org/tutorials/common/development/qt_set_up_on_cubieboard

### Building Qt 5 from Git
http://wiki.qt.io/Building_Qt_5_from_Git

### Compiling Qt5.5 for LeMaker Guitar
http://wiki.lemaker.org/Compiling_Qt5.5_for_LeMaker_Guitar


### Qt - Writing a file with QTextStream 
https://stackoverflow.com/questions/24855090/qt-writing-a-file-with-qtextstream-adds-empty-new-lines-to-the-text

It works for me like a charm.

input.txt
DA3MTkyMjE0NDdaFw0xODA2MDYyMjE0NDdaMDcxEzARBgNVBAMMCnVqY2E2bjku
anAxEzARBgNVBAoMCnZtamMgMm5vYjMxCzAJBgNVBAYTAlVTMIIBIjANBgkqhkiG
9w0BAQEFAAOCAQ8AMIIBCgKCAQEAz0+a0BEJEkPwNq7BEplV81+++wzonVAWWcqe
main.cpp
#include <QTextStream>
#include <QFile>
#include <QDebug>
#include <QByteArray>

int main()
{
    QFile inFile("input.txt");
    inFile.open(QIODevice::ReadOnly | QIODevice::Text);
    QByteArray inputData = inFile.readAll();

    QFile caFile("output.txt");
    caFile.open(QIODevice::WriteOnly | QIODevice::Text);

    if(!caFile.isOpen()){
        qDebug() << "- Error, unable to open" << "outputFilename" << "for output";
    }
    QTextStream outStream(&caFile);
    outStream << inputData;
    caFile.close();
    return 0;
}
main.pro
TEMPLATE = app
TARGET = main
QT = core
SOURCES += main.cpp
Build and Run
qmake && make && ./main
output.txt
DA3MTkyMjE0NDdaFw0xODA2MDYyMjE0NDdaMDcxEzARBgNVBAMMCnVqY2E2bjku
anAxEzARBgNVBAoMCnZtamMgMm5vYjMxCzAJBgNVBAYTAlVTMIIBIjANBgkqhkiG
9w0BAQEFAAOCAQ8AMIIBCgKCAQEAz0+a0BEJEkPwNq7BEplV81+++wzonVAWWcqe

### Знакомим Qt с Raspberry Pi 3
https://geektimes.ru/post/281744/

### Arduino в Linux: настраиваем Qt Creator в качестве среды разработки
https://geektimes.ru/post/295469/

### сетевая система хранения данных (Samba)
sudo apt-get install samba
smbd -V
### Установить права на чтение и запись для директории
chmod 666 /home/pi/nas_all/
/home/pi/nas_all/

sudo nano /etc/samba/smb.conf
[all]
path = home/pi/nas_all
guest ok = Yes
read only = No

sudo service samba restart

















