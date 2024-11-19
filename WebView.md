# como habilitar WebView 

abrimos el archivo borramos lo que esta por defecto y luego 👍 

![image](https://github.com/user-attachments/assets/09dee5de-d9ad-4942-bd71-ce8320709d30)


```
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="_Sulfonet.MainPage"
             Title="Sulfonet WebView">
    
        <!-- WebView para cargar la página -->

    <Grid>
        <!-- WebView para mostrar la página web -->
        <WebView x:Name="miWebView"
                 HorizontalOptions="FillAndExpand"
                 VerticalOptions="FillAndExpand" />
    </Grid>


</ContentPage>



```

## Escribiendo c# la logica 

```
namespace _Sulfonet
{
    public partial class MainPage : ContentPage
    {
        public MainPage()
        {
            InitializeComponent();

            // Verificar la conectividad a Internet
            var conexion = Connectivity.NetworkAccess;
            if (conexion == NetworkAccess.Internet)
            {
                // Cargar la página web en el WebView
                miWebView.Source = "https://fofimatic-ultimate-fofigest-a2c8cfg9dpeneqew.canadacentral-01.azurewebsites.net/";
            }
            else
            {
                // Mostrar un mensaje de error si no hay conexión
                DisplayAlert("Error", "No tienes internet, verifica tu conexión", "OK");
            }
        }
    }
}



```
### En caso de que no funcione mira este video 👍 

https://www.youtube.com/watch?v=SMu-DVQTu_4


### Ajustes para iOS
Permitir cargas HTTP en Info.plist: Agrega la siguiente configuración a Platforms/iOS/Info.plist para habilitar el acceso a recursos HTTP:
xml
Copiar código


```
<uses-permission android:name="android.permission.INTERNET" />
```

```
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>

```
Ajustes para iOS
Permitir cargas HTTP en Info.plist: Agrega la siguiente configuración a Platforms/iOS/Info.plist para habilitar el acceso a recursos HTTP:
xml
Copiar código


