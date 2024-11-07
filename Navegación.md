# Navegación:

## Menu hamburguesa:
Cambiamos  **“Shell. FlyoutBehavior="Flyout">”** y dara aspecto de menu de hamburguesa:
```
<? xml version="1.0" encoding="UTF-8" ?>
<Shell
x:Class="WisdomPetMedicine.AppShell"
xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
xmlns : local="clr-namespace: WisdomPetMedicine"
Shell. FlyoutBehavior="Flyout">

<ShellContent
Title="Home"
ContentTemplate="{DataTemplate local:MainPage}"
Route="MainPage" />

</Shell>
```


## Agregar paginas :
1.Crea una carpeta  llamada **Views** 

2.Dentro de la carpeta **Views**  guardar una nueva pagina   **.NET MAUI ContentPage (XAML**) y nómbralo como “AboutPage.xaml”.

3.Analiza la linea 7 , de la imagen  donde agregamos la carpera

4.En la desde la linea 10 a la 18 se veran reflejados la navegacion , como debe estar escrito.
      


![image](https://github.com/user-attachments/assets/84d3ba12-44c1-422a-84e9-7bece35c877d)

Luego tendríamos que hacer un par de cambios con las carpetas en el codigo , pero te dejo el codigo ejemplo comentando para que sepas que cambios hacers 




