# 📓 Cuaderno de Apuntes: C# y Windows Forms (`PrimeraIFAZ`)

Este cuaderno recopila todos los conceptos, propiedades, eventos y patrones de código vistos en el proyecto **Windows Forms**, organizados como una guía de referencia rápida.

---

## 1. Estructura Base y Ciclo de Vida de la Aplicación

### Punto de entrada (`Program.cs`)
Toda aplicación Windows Forms arranca desde el método `Main` en `Program.cs`:
* **`ApplicationConfiguration.Initialize()`**: Carga la configuración visual (fuentes, DPI, estilos) de la aplicación.
* **`Application.Run(new Form1())`**: Inicia el bucle de mensajes de Windows y abre la ventana principal (`Form1`).

### Constructores de un Formulario (`Form`)
* **Constructor por defecto (`public Form1()`)**: Siempre debe llamar a `InitializeComponent()`, que es el método generado en `.Designer.cs` encargado de instanciar y posicionar todos los controles en pantalla.
* **Constructores sobrecargados (`public Form2(string accion, string nombre, bool negro)`)**: Permiten recibir datos desde otra pantalla en el momento en que se crea la ventana.
* **Evento `Load` (`Form1_Load`)**: Se ejecuta automáticamente justo antes de que el formulario se muestre por primera vez.

---

## 2. Referencia Rápida de Propiedades y Eventos (Estilo API)

### Textos y Colores
* **Cambiar el texto de un control (`Label`, `Button`, `TextBox`)**:
  ```csharp
  label1.Text = "Aceptar";
  button3.Text = "ENVIAR";
  ```
* **Cambiar el color de la letra (primer plano)**:
  ```csharp
  label1.ForeColor = System.Drawing.Color.Green;
  ```
* **Cambiar el color de fondo de un botón o de la propia ventana (`this`)**:
  ```csharp
  button1.BackColor = System.Drawing.Color.Red;
  this.BackColor = System.Drawing.Color.Black;
  ```

### Identificar el origen de un evento (`sender`)
Cuando un método maneja un evento, el parámetro `sender` contiene la referencia al control exacto que lo disparó:
```csharp
if (sender == button1)
{
    // Acción específica si el clic vino de button1
}
```

### Modo Oscuro con `CheckBox` (`CheckedChanged`)
La propiedad `.Checked` devuelve `true` si la casilla está marcada y `false` si está desmarcada:
```csharp
if (checkBox1.Checked)
{
    this.BackColor = System.Drawing.Color.Black;
}
else
{
    this.BackColor = System.Drawing.Color.White;
}
```

### Visibilidad y Tamaño de Paneles (Menú Desplegable)
* **Ocultar o mostrar controles**: Se controla con la propiedad booleana `.Visible`.
  ```csharp
  richTextBox1.Visible = true;  // Mostrar
  richTextBox1.Visible = false; // Ocultar
  ```
* **Modificar el ancho de un panel**: Se lee y modifica mediante `.Width`.
  ```csharp
  if (panel1.Width < 182)
  {
      panel1.Width = 300; // Expandir panel
  }
  else
  {
      panel1.Width = 41;  // Contraer panel
  }
  ```

---

## 3. Comunicación entre Pantallas (`Form1` $\rightarrow$ `Form2`)

Para pasar información de una ventana a otra se siguen tres pasos:

1. **En la ventana destino (`Form2`)**: Se crean campos privados para guardar los datos y un constructor que los reciba:
   ```csharp
   private string Accion = string.Empty;
   private string Nombre = string.Empty;

   public Form2(string accion, string nombre, bool negro)
   {
       InitializeComponent();
       this.Accion = accion;
       this.Nombre = nombre;
       this.BackColor = negro ? Color.Black : Color.White;
   }
   ```
2. **En la ventana origen (`Form1`)**: Se instancia `Form2` pasando los valores como argumentos y se muestra con `.Show()` (no bloquea `Form1`) o `.ShowDialog()` (ventana modal):
   ```csharp
   Form2 fr2 = new Form2(textBox1.Text, textBox2.Text, checkBox1.Checked);
   fr2.Show();
   ```
3. **Uso en `Form2`**: Dentro de cualquier evento de `Form2` (por ejemplo, al pulsar un botón), ya se pueden usar `this.Nombre` y `this.Accion` para asignarlos a etiquetas (`label1.Text = this.Nombre;`).

---

## 4. Sistema de Archivos y Cuadros de Diálogo

### Seleccionar y listar una carpeta (`FolderBrowserDialog`)
Código documentado paso a paso:

```csharp
// Crea una instancia del diálogo para seleccionar una carpeta.
// El bloque "using" libera automáticamente los recursos del diálogo al terminar.
using (FolderBrowserDialog folderDialog = new FolderBrowserDialog())
{
    // Muestra la ventana de selección y comprueba si el usuario pulsó "Aceptar" (DialogResult.OK).
    if (folderDialog.ShowDialog() == DialogResult.OK)
    {
        // Obtiene la ruta completa de la carpeta elegida por el usuario.
        string selectedPath = folderDialog.SelectedPath;

        // Borra el contenido anterior del RichTextBox antes de mostrar los nuevos resultados.
        richTextBox1.Clear();

        // Obtiene un array con las rutas de las subcarpetas dentro de la carpeta seleccionada.
        string[] directories = Directory.GetDirectories(selectedPath);

        // Obtiene un array con las rutas de los archivos dentro de la carpeta seleccionada.
        string[] ficheros = Directory.GetFiles(selectedPath);

        // Recorre todas las subcarpetas y las añade al RichTextBox con un salto de línea.
        foreach (string dir in directories)
        {
            richTextBox1.AppendText(dir + Environment.NewLine);
        }

        // Añade un espacio o salto de línea entre el listado de carpetas y el de archivos.
        richTextBox1.AppendText(Environment.NewLine);

        // Recorre todos los archivos y los añade al RichTextBox con un salto de línea.
        foreach (string fichero in ficheros)
        {
            richTextBox1.AppendText(fichero + Environment.NewLine);
        }
    }
}
```

### Seleccionar y leer un archivo (`OpenFileDialog` y `StreamReader`)
* **`OpenFileDialog`**: Permite elegir un archivo concreto; su ruta completa se obtiene en `dialogo.FileName`.
* **`StreamReader`**: Lee el archivo línea a línea.
* **Importante (`=` vs `AppendText`)**:
  * Si usas `richTextBox1.Text = linea;` dentro de un bucle `while`, **sobrescribirás** cada línea y solo quedará la última.
  * Para acumular todo el texto sin borrar lo anterior, usa `richTextBox1.AppendText(linea + Environment.NewLine);`.

---

## 5. Buenas Prácticas y Errores Comunes a Evitar

1. **No llamar a `Directory.GetFiles(rutaArchivo)`**: Este método espera la ruta de una **carpeta**, no de un archivo; pasarle un fichero provoca una excepción.
2. **Cuidado con el evento `TextChanged` en `RichTextBox`**: Si ocultas el control (`Visible = false`) dentro de su propio `TextChanged`, desaparecerá en cuanto cargues texto en él por código.
3. **Cerrar flujos de lectura (`StreamReader`)**: Usa siempre `using (StreamReader sr = new StreamReader(filePath))` para que el archivo no quede bloqueado en Windows tras leerlo.
4. **Sobrescritura en constructores**: Si asignas dos veces seguidas la misma propiedad (`button3.Text = accion; button3.Text = nombre;`), prevalecerá siempre la última asignación.

---

## 6. Ejercicio Práctico de Repaso

**Objetivo**: Crear una aplicación Windows Forms (`PracticaIFAZ`) con dos pantallas (`Form1` y `Form2`).

1. **`Form1` - Login y Tema**:
   * Campos privados para usuario y contraseña y un `CheckBox` de **Modo Oscuro** que alterne `this.BackColor` entre negro y blanco.
   * Un `Panel` lateral desplegable que cambie su `.Width` y la propiedad `.Visible` de los campos de login al pulsar un botón o icono.
2. **`Form1` - Explorador y Lector**:
   * Tras validar credenciales (mostrando `MessageBox.Show` si son incorrectas), permitir explorar una carpeta con `FolderBrowserDialog` y leer un archivo completo con `OpenFileDialog` mostrando el resultado en un `RichTextBox` mediante métodos `Mostrar()` y `NoMostrar()`.
3. **Paso de datos a `Form2`**:
   * Un botón que abra `Form2` pasándole por constructor el nombre de usuario, la acción realizada y el estado del modo oscuro.
   * En `Form2`, aplicar el color de fondo recibido y mostrar el usuario y la acción en dos `Label` distintos al pulsar un botón.
  
# Reducción y restauración de `panel1` desde `pictureBox1`

Fragmento de **C# (Windows Forms)** que alterna `panel1` entre su tamaño original y el tamaño de `pictureBox1` al hacer clic en este último, cambiando la imagen mostrada y forzando el redibujado de ambos controles.

## Código C#

```csharp
/// <summary>
/// Almacena el ancho original de <see cref="panel1"/> antes de reducirlo.
/// El valor <c>-1</c> indica que aún no se ha guardado.
/// </summary>
private int anchoOriginalPanel = -1;

/// <summary>
/// Almacena el alto original de <see cref="panel1"/> antes de reducirlo.
/// El valor <c>-1</c> indica que aún no se ha guardado.
/// </summary>
private int altoOriginalPanel = -1;

/// <summary>
/// Indica si <see cref="panel1"/> se encuentra actualmente reducido (<c>true</c>)
/// o en su tamaño original (<c>false</c>).
/// </summary>
private bool panelReducido = false;

/// <summary>
/// Alterna el tamaño de <see cref="panel1"/> entre su tamaño original y el tamaño de
/// <see cref="pictureBox1"/>, y actualiza la imagen mostrada al hacer clic en el <see cref="PictureBox"/>.
/// </summary>
/// <param name="sender">El control que originó el evento (normalmente <see cref="pictureBox1"/>).</param>
/// <param name="e">Argumentos del evento de clic.</param>
private void pictureBox1_Click(object sender, EventArgs e)
{
    // Guarda las dimensiones iniciales del panel solo la primera vez que se pulsa
    if (anchoOriginalPanel == -1)
    {
        anchoOriginalPanel = panel1.Width;
        altoOriginalPanel = panel1.Height;
    }

    // Elimina cualquier imagen de fondo para evitar que se superponga a la imagen principal
    pictureBox1.BackgroundImage = null;

    if (!panelReducido)
    {
        // Ajusta el panel al tamaño actual de pictureBox1 y cambia a la imagen de estado reducido
        panel1.Width = pictureBox1.Width;
        panel1.Height = pictureBox1.Height;
        pictureBox1.Image = Properties.Resources.descarga__1_;
        panelReducido = true;
    }
    else
    {
        // Restaura el panel a su tamaño original y vuelve a la imagen inicial
        panel1.Width = anchoOriginalPanel;
        panel1.Height = altoOriginalPanel;
        pictureBox1.Image = Properties.Resources.descarga;
        panelReducido = false;
    }

    // Fuerza el redibujado inmediato de ambos controles para reflejar los cambios en pantalla
    pictureBox1.Refresh();
    panel1.Refresh();
}
    // Fuerza el redibujado inmediato de ambos controles para reflejar los cambios en pantalla
    pictureBox1.Refresh();
    panel1.Refresh();
}

# Abrir un formulario hijo dentro de un panel en WinForms

Método en **C# (Windows Forms)** que carga un `Form` hijo dentro de `panelContenedor`, reemplazando el control previo si existía y adaptando el formulario al espacio del panel.

## Código C#

```csharp
/// <summary>
/// Muestra un formulario hijo dentro de <see cref="panelContenedor"/>, sustituyendo
/// cualquier control cargado previamente en el contenedor.
/// </summary>
/// <param name="formularioHijo">Instancia del <see cref="Form"/> que se incrustará en el panel.</param>
private void AbrirFormEnPanel(Form formularioHijo)
{
    // 1. Opcional: quitar el control anterior si solo se permite uno activo dentro del panel
    if (this.panelContenedor.Controls.Count > 0)
    {
        this.panelContenedor.Controls.RemoveAt(0);
    }

    // 2. Configurar el formulario hijo para comportarse como un control embebido
    formularioHijo.TopLevel = false; // Permite añadirlo a la colección Controls de otro contenedor
    formularioHijo.FormBorderStyle = FormBorderStyle.None; // Opcional: elimina barra de título y bordes
    formularioHijo.Dock = DockStyle.Fill; // Ajusta el formulario para ocupar todo el panelContenedor

    // 3. Añadir al panel, guardar la referencia y mostrar el formulario
    this.panelContenedor.Controls.Add(formularioHijo);
    this.panelContenedor.Tag = formularioHijo; // Guarda el formulario activo en Tag para consultarlo luego
    formularioHijo.Show();
}
