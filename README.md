<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Mariana</title>
<style>
/* Ejemplo de estilo básico para organizar */
.topnav {
  background-color: #ff1111;
  overflow: hidden;
}
.topnav a {
  float: left;
  color: #f2f2f2;
  padding: 14px 16px;
  text-decoration: none;
}
.row {
  display: flex;
}
.row__column {
  flex: 1;
  padding: 10px;
}
.footer {
  text-align: center;
  padding: 10px;
  background-color: #f1f1f1;
}
</style>
</head>
<body>

<h1>PIZZA HUT</h1>

<!-- Crear el menú -->
<div class="topnav">
  <a href="https://www.pizzahut.com.sv/">INICIO</a>
  <a href="#">MISION</a>
  <a href="#">VISION</a>
  <a href="https://www.nintendo.com/us/">ORANTES</a>
</div>

<!-- Cuerpo de la página -->
<div class="row">
  <div class="row__column side">
    <h2>PIZZA</h2>
    <p>VENTA DE PIZZA HUT.</p>
  </div>
  <div class="row__column middle">
    <h2>BIENVENIDOS A UN MUNDO LLENO DE SABOR</h2>
    <p>SABOR UNICO</p>
  </div>
  <div class="row__column side">
    <h2>MEJORES PIZZAS</h2>
    <p>"EL SABOR DE LA TRADICION EN CADA PORCION"</p>
  </div>
</div>

<!-- Pie de Página -->
<div class="footer">
  <h3>PIZZA HUT</h3>
</div>

<div class="footer">
  <h3>AMANTES DEL SABOR</h3>
</div>

<div class="footer">
  <h3>PIZZAS</h3>
</div>

<!-- Audio -->
<audio controls>
  <source src="lapaz.mp3" type="audio/mp3">
  Tu navegador no soporta audio HTML5.
</audio>

<!-- Imágenes en movimiento -->
<marquee>
  <img src="c:\Users\MINEDUCYT\Desktop\carpeta de imagenes de html\pizza.png" width="400" height="200" alt="Imagenes en movimiento">
</marquee>

<marquee behavior="alternate">
  <img src="c:\Users\MINEDUCYT\Desktop\carpeta de imagenes de html\images pizza.png" width="400" height="200"
       onmouseover="this.src='nip2.jpg'"
       onmouseout="this.src='Cari2.png'"
       alt="Imagen alternativa">
</marquee>

<!-- Video -->
<video width="600" height="400" controls>
  <source src="c:\Users\MINEDUCYT\Downloads\WhatsApp Video 2025-09-24 at 3.47.48 PM.mp4"video/mp4"
" type="video/mp4">
</video>

<!-- Enlaces finales -->
<p><a href="Base Access China.html">Registros</a></p>
<p><a href="index.html">A hoja 2</a></p>
<p><a href="iindex.htm">A hoja 3</a></p>

</body>
</html>
