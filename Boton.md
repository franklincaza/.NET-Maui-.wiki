
# Propiedades Completas para el Botón en .NET MAUI

| **Propiedad**           | **Tipo**               | **Descripción**                                                                                           |
|-------------------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| `Text`                  | `string`               | Define el texto que se muestra en el botón.                                                               |
| `TextColor`             | `Color`                | Establece el color del texto.                                                                             |
| `BackgroundColor`       | `Color`                | Define el color de fondo del botón.                                                                       |
| `FontSize`              | `double`               | Tamaño de la fuente del texto del botón.                                                                  |
| `FontAttributes`        | `FontAttributes`       | Define el estilo de la fuente (por ejemplo, `Bold`, `Italic`).                                            |
| `FontFamily`            | `string`               | Especifica la familia de fuentes que se utilizará para el texto.                                          |
| `Padding`               | `Thickness`            | Ajusta el relleno interno (padding) del botón.                                                            |
| `CornerRadius`          | `int`                  | Define el radio de las esquinas del botón para crear bordes redondeados.                                  |
| `BorderColor`           | `Color`                | Color del borde del botón.                                                                                |
| `BorderWidth`           | `double`               | Define el grosor del borde.                                                                               |
| `WidthRequest`          | `double`               | Establece un ancho específico para el botón.                                                              |
| `HeightRequest`         | `double`               | Establece una altura específica para el botón.                                                            |
| `HorizontalOptions`     | `LayoutOptions`        | Controla la alineación horizontal (`Start`, `Center`, `End`, `Fill`).                                     |
| `VerticalOptions`       | `LayoutOptions`        | Controla la alineación vertical (`Start`, `Center`, `End`, `Fill`).                                       |
| `IsEnabled`             | `bool`                 | Activa o desactiva el botón (si `false`, el botón estará desactivado).                                    |
| `IsVisible`             | `bool`                 | Controla la visibilidad del botón (si `false`, el botón no se muestra).                                   |
| `ImageSource`           | `ImageSource`          | Establece una imagen en el botón (puede ser un ícono o gráfico).                                          |
| `ContentLayout`         | `ButtonContentLayout`  | Define la posición de la imagen en relación con el texto (`Left`, `Right`, `Top`, `Bottom`).           |
| `Command`               | `ICommand`             | Asigna un comando que se ejecuta al hacer clic en el botón.                                               |
| `CommandParameter`      | `object`               | Parámetro que se envía al comando cuando se ejecuta.                                                      |
| `Opacity`               | `double`               | Define la opacidad del botón (0 completamente transparente, 1 completamente opaco).                       |
| `Rotation`              | `double`               | Rota el botón en grados (0-360).                                                                          |
| `RotationX`             | `double`               | Rota el botón sobre el eje X.                                                                             |
| `RotationY`             | `double`               | Rota el botón sobre el eje Y.                                                                             |
| `Scale`                 | `double`               | Escala el botón (1 es el tamaño normal, valores mayores o menores escalan el botón).                      |
| `TranslationX`          | `double`               | Posición del botón en el eje X (horizontal) en relación con su posición original.                         |
| `TranslationY`          | `double`               | Posición del botón en el eje Y (vertical) en relación con su posición original.                           |
| `AnchorX`               | `double`               | Define el punto de anclaje en el eje X para transformaciones de rotación y escala.                        |
| `AnchorY`               | `double`               | Define el punto de anclaje en el eje Y para transformaciones de rotación y escala.                        |
| `Shadow`                | `Shadow`               | Aplica sombra al botón con propiedades como color, opacidad, desplazamiento y radio de desenfoque.       |
| `AutomationId`          | `string`               | Identificador único para automatización y pruebas.                                                        |
| `SemanticProperties.Hint` | `string`            | Texto alternativo para accesibilidad (describe la función del botón).                                     |
| `Style`                 | `Style`                | Aplica un estilo personalizado predefinido para el botón.                                                 |
| `Triggers`              | `ICollection<TriggerBase>` | Lista de disparadores que aplican cambios en respuesta a eventos o condiciones específicas.     |
| `VisualStateManager.VisualStateGroups` | `ICollection<VisualStateGroup>` | Define visual states para cambios de estilo en estados como `Pressed` o `Disabled`. |
| `Margin`                | `Thickness`            | Ajusta el margen alrededor del botón.                                                                     |
| `ZIndex`                | `int`                  | Define la posición en la pila de visualización de elementos, donde un valor mayor indica estar más adelante. |
| `Clip`                  | `Geometry`             | Define una geometría de recorte para el botón (como formas para cortar parte de la vista).                |
| `BindableLayout.ItemsSource` | `IEnumerable`    | Proporciona una colección para mostrar en un diseño enlazable dentro del botón, si es necesario.          |
| `BindableLayout.ItemTemplate` | `DataTemplate`  | Establece la plantilla de elementos si se utiliza `ItemsSource`.                                          |
| `BindableLayout.EmptyView` | `object`           | Establece un contenido que se mostrará si `ItemsSource` está vacío.                                       |
| `BindableLayout.EmptyViewTemplate` | `DataTemplate` | Establece una plantilla de visualización si `EmptyView` es especificado.                           |

---

Estas propiedades te dan control total sobre el aspecto y el comportamiento del botón en .NET MAUI.
