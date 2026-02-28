<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Galerie Portfolio Lightbox</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      text-align: center;
      background-color: #f5f5f5;
    }

    h1 {
      color: #333;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      margin-top: 20px;
      padding: 10px;
    }

    .gallery img {
      width: 100%;
      height: auto;
      border-radius: 10px;
      transition: transform 0.3s, box-shadow 0.3s;
      cursor: pointer;
    }

    .gallery img:hover {
      transform: scale(1.05);
      box-shadow: 0 10px 20px rgba(0,0,0,0.2);
    }

    /* Lightbox */
    .lightbox {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.8);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 1000;
    }

    .lightbox img {
      max-width: 90%;
      max-height: 90%;
      border-radius: 10px;
    }

    .lightbox:target {
      display: flex;
    }

    .close {
      position: absolute;
      top: 20px;
      right: 30px;
      color: #fff;
      font-size: 30px;
      font-weight: bold;
      text-decoration: none;
    }
  </style>
</head>
<body>

  <h1>Ma Galerie avec Lightbox</h1>
  <p>Clique sur une image pour l’agrandir !</p>

  <div class="gallery">
    <a href="#img1"><img src="images/photo1.jpg" alt="Photo 1"></a>
    <a href="#img2"><img src="images/photo2.jpg" alt="Photo 2"></a>
    <a href="#img3"><img src="images/photo3.jpg" alt="Photo 3"></a>
    <a href="#img4"><img src="images/photo4.jpg" alt="Photo 4"></a>
    <a href="#logo"><img src="images/logo.svg" alt="Logo"></a>
  </div>

  <!-- Lightbox images -->
  <div id="img1" class="lightbox">
    <a href="#" class="close">&times;</a>
    <img src="images/photo1.jpg" alt="Photo 1">
  </div>

  <div id="img2" class="lightbox">
    <a href="#" class="close">&times;</a>
    <img src="images/photo2.jpg" alt="Photo 2">
  </div>

  <div id="img3" class="lightbox">
    <a href="#" class="close">&times;</a>
    <img src="images/photo3.jpg" alt="Photo 3">
  </div>

  <div id="img4" class="lightbox">
    <a href="#" class="close">&times;</a>
    <img src="images/photo4.jpg" alt="Photo 4">
  </div>

  <div id="logo" class="lightbox">
    <a href="#" class="close">&times;</a>
    <img src="images/logo.svg" alt="Logo">
  </div>

</body>
</html>
