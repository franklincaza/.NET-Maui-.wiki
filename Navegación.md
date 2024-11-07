**# Navegación:**

**### Menu hamburguesa:**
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
________________________________________________________________________________

**# Agregar paginas :**
1.	Crea una carpeta  llamada ** Wiews**  
2.	Dentro de la carpeta ** Wiews** guardar una nueva pagina  ** .NET MAUI ContentPage (XAML)** y nómbralo como “AboutPage.xaml”.
3.	Pasamos el 

