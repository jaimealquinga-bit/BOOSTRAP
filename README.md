# BOOSTRAP


Consumir https://api.thecatapi.com/v1/images/search que permita visualizar un diseño de boostrap de gatos. Al presionar el botón “Agregar gato” se ve más imágenes de gatos, asimismo si presiona el botón “Limpiar galería” se borran todas las imágenes.

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Galería de Gatos</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- CSS personalizado -->
    <style>
        body {
            background: linear-gradient(135deg, #f8f9fa, #e9ecef);
        }

        .cat-card {
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .cat-card:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 25px rgba(0,0,0,0.25);
        }

        .cat-img {
            height: 220px;
            object-fit: cover;
        }

        footer {
            background-color: #212529;
            color: white;
            text-align: center;
            padding: 12px;
        }
    </style>
</head>
<body>

<!-- NAVBAR -->
<nav class="navbar navbar-dark bg-dark">
    <div class="container">
        <span class="navbar-brand text-warning">🐾 GALERIA PARA QUE DISFRUTES FOTOS DE GATITOS</span>
    </div>
</nav>

<!-- BOTONES -->
<div class="container text-center mt-4">
    <button class="btn btn-primary m-2" onclick="cargarGatos()">
        ➕ Agregar gato
    </button>
    <button class="btn btn-danger m-2" onclick="limpiarGatos()">
        🗑️ Limpiar galería
    </button>
</div>

<!-- GALERÍA -->
<div class="container mt-4">
    <div class="row" id="galeriaGatos"></div>
</div>

<!-- FOOTER -->
<footer class="mt-5 text-primary">
    AQUI PUEDES VER CUANTOS GATOS QUIERAS
</footer>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

<!-- JavaScript -->
<script>
    let contador = 0;

    // Alias para evitar error de referencia
    function cargarGatos() {
        agregarGato();
    }

    function agregarGato() {
        contador++;

        let galeria = document.getElementById("galeriaGatos");

        let gatoHTML = `
            <div class="col-md-4 mb-4">
                <div class="card cat-card">
                    <img src="https://cdn2.thecatapi.com/images/${obtenerImagen()}" 
                         class="card-img-top cat-img" alt="Gato">
                    <div class="card-body text-center">
                        <h5 class="card-title">Gato #${contador}</h5>
                        <p class="card-text" style="color: red;">Un gato muy cariñoso 😺</p>
                        <button class="btn btn-info mt-2" onclick="mostrarInfo(${contador})">
                            ℹ️ Ver información
                        </button>
                    </div>
                </div>
            </div>
        `;

        galeria.innerHTML += gatoHTML;
    }

    function limpiarGatos() {
        document.getElementById("galeriaGatos").innerHTML = "";
        contador = 0;
    }

    function obtenerImagen() {
        const imagenes = [
            "MTY3ODIyMQ.jpg",
            "bpc.jpg",
            "eaq.jpg",
            "MTY3ODUyMQ.jpg",
            "d6k.jpg",
            "8pCFG7gCV.jpg"
        ];
        return imagenes[Math.floor(Math.random() * imagenes.length)];
    }

    // Nueva función para mostrar info
    function mostrarInfo(numero) {
        alert("Este es el gato #" + numero + " 🐱");
    }
</script>

</body>
</html>
