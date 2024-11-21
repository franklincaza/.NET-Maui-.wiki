
# Grid
## Tutorial: Usar `<Grid>` en .NET MAUI explicado para principiantes

El `<Grid>` en .NET MAUI organiza elementos en filas y columnas. ¡Es como una tabla!

## Conceptos básicos
- **Filas**: Áreas horizontales de la tabla.
- **Columnas**: Áreas verticales de la tabla.
- **Coordenadas**: Cada celda tiene una posición (`Grid.Row`, `Grid.Column`).

## Crear una cuadrícula
```xml
<Grid>
    <!-- Definir las columnas -->
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>

    <!-- Primera columna: Texto -->
    <Label 
        Text="Linterna" 
        FontSize="20" 
        VerticalOptions="Center" 
        HorizontalOptions="Start" 
        Padding="10" />

    <!-- Segunda columna: Switch -->
    <Switch
        x:Name="FlashlightSwitch"
        Toggled="FlashlightSwitch_Toggled"
        Scale="1.5"
        WidthRequest="200"
        HeightRequest="100"
        Grid.Column="1"
        VerticalOptions="Center"
        HorizontalOptions="Start" />
</Grid>
