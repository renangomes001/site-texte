<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Estilo Único - Brechó Sustentável</title>
    <style>
        /* Estilos Gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f9f3f0;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        /* Cabeçalho */
        header {
            background-color: #fff;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }
        
        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #8a5d3b;
        }
        
        .logo span {
            color: #d4a373;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 20px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: #8a5d3b;
        }
        
        .icons a {
            margin-left: 15px;
            color: #333;
            text-decoration: none;
            font-size: 18px;
        }
        
        /* Banner */
        .banner {
            background-image: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1567401893414-76b7b1e5a7a5?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            height: 500px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }
        
        .banner-content h1 {
            font-size: 48px;
            margin-bottom: 20px;
        }
        
        .banner-content p {
            font-size: 18px;
            margin-bottom: 30px;
            max-width: 700px;
        }
        
        .btn {
            display: inline-block;
            background-color: #8a5d3b;
            color: white;
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            transition: background-color 0.3s;
        }
        
        .btn:hover {
            background-color: #6d4c2e;
        }
        
        /* Categorias */
        .section-title {
            text-align: center;
            margin: 50px 0 30px;
            font-size: 32px;
            color: #333;
        }
        
        .categories {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 50px;
        }
        
        .category {
            position: relative;
            height: 300px;
            overflow: hidden;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .category img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .category:hover img {
            transform: scale(1.1);
        }
        
        .category-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.7));
            padding: 20px;
            color: white;
        }
        
        .category-overlay h3 {
            margin-bottom: 10px;
        }
        
        /* Produtos */
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 50px;
        }
        
        .product {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .product:hover {
            transform: translateY(-10px);
        }
        
        .product img {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }
        
        .product-info {
            padding: 20px;
        }
        
        .product-info h3 {
            margin-bottom: 10px;
        }
        
        .product-info p {
            color: #8a5d3b;
            font-weight: bold;
            margin-bottom: 15px;
        }
        
        /* Sobre */
        .about {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
            margin-bottom: 50px;
        }
        
        .about-image img {
            width: 100%;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .about-content h2 {
            margin-bottom: 20px;
        }
        
        .about-content p {
            margin-bottom: 15px;
        }
        
        /* Newsletter */
        .newsletter {
            background-color: #8a5d3b;
            color: white;
            padding: 50px 0;
            text-align: center;
        }
        
        .newsletter h2 {
            margin-bottom: 20px;
        }
        
        .newsletter p {
            max-width: 600px;
            margin: 0 auto 30px;
        }
        
        .newsletter-form {
            display: flex;
            max-width: 500px;
            margin: 0 auto;
        }
        
        .newsletter-form input {
            flex: 1;
            padding: 15px;
            border: none;
            border-radius: 30px 0 0 30px;
        }
        
        .newsletter-form button {
            background: #333;
            color: white;
            border: none;
            padding: 0 20px;
            border-radius: 0 30px 30px 0;
            cursor: pointer;
        }
        
        /* Footer */
        footer {
            background: #333;
            color: white;
            padding: 50px 0 20px;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-bottom: 30px;
        }
        
        .footer-column h3 {
            margin-bottom: 20px;
            font-size: 18px;
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column ul li a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-column ul li a:hover {
            color: white;
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
        }
        
        .social-icons a {
            color: white;
            font-size: 20px;
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #555;
        }
        
        /* Responsividade */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin: 20px 0;
            }
            
            .about {
                grid-template-columns: 1fr;
            }
            
            .banner-content h1 {
                font-size: 36px;
            }
        }
    </style>
</head>
<body>
    <!-- Cabeçalho -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">Estilo <span>Único</span></div>
                <nav>
                    <ul>
                        <li><a href="#">Início</a></li>
                        <li><a href="#">Produtos</a></li>
                        <li><a href="#">Categorias</a></li>
                        <li><a href="#">Sobre</a></li>
                        <li><a href="#">Contato</a></li>
                    </ul>
                </nav>
                <div class="icons">
                    <a href="#"><i class="fas fa-search"></i></a>
                    <a href="#"><i class="fas fa-user"></i></a>
                    <a href="#"><i class="fas fa-shopping-cart"></i></a>
                </div>
            </div>
        </div>
    </header>

    <!-- Banner Principal -->
    <section class="banner">
        <div class="banner-content">
            <h1>Moda sustentável com estilo único</h1>
            <p>Descubra peças exclusivas que contam histórias e ajudam o planeta</p>
            <a href="#" class="btn">Explorar Coleção</a>
        </div>
    </section>

    <!-- Categorias -->
    <section class="container">
        <h2 class="section-title">Categorias</h2>
        <div class="categories">
            <div class="category">
                <img src="https://images.unsplash.com/photo-1529903384028-929ae5dccdf1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Roupas Femininas">
                <div class="category-overlay">
                    <h3>Feminino</h3>
                    <a href="#">Ver mais</a>
                </div>
            </div>
            <div class="category">
                <img src="https://images.unsplash.com/photo-1617137968427-85924c800a22?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Roupas Masculinas">
                <div class="category-overlay">
                    <h3>Masculino</h3>
                    <a href="#">Ver mais</a>
                </div>
            </div>
            <div class="category">
                <img src="https://images.unsplash.com/photo-1519238263530-99bdd11df2ea?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Acessórios">
                <div class="category-overlay">
                    <h3>Acessórios</h3>
                    <a href="#">Ver mais</a>
                </div>
            </div>
            <div class="category">
                <img src="https://images.unsplash.com/photo-1594633312681-425c7b97ccd1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Calçados">
                <div class="category-overlay">
                    <h3>Calçados</h3>
                    <a href="#">Ver mais</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Produtos em Destaque -->
    <section class="container">
        <h2 class="section-title">Destaques</h2>
        <div class="products">
            <div class="product">
                <img src="https://images.unsplash.com/photo-1594633312681-425c7b97ccd1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Produto 1">
                <div class="product-info">
                    <h3>Vestido Floral Anos 70</h3>
                    <p>R$ 89,90</p>
                    <a href="#" class="btn">Comprar</a>
                </div>
            </div>
            <div class="product">
                <img src="https://images.unsplash.com/photo-1552374196-c4e7ffc6e126?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Produto 2">
                <div class="product-info">
                    <h3>Jaqueta Jeans Vintage</h3>
                    <p>R$ 129,90</p>
                    <a href="#" class="btn">Comprar</a>
                </div>
            </div>
            <div class="product">
                <img src="https://images.unsplash.com/photo-1582142306909-195724d3a58c?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Produto 3">
                <div class="product-info">
                    <h3>Blusa de Seda Anos 90</h3>
                    <p>R$ 69,90</p>
                    <a href="#" class="btn">Comprar</a>
                </div>
            </div>
            <div class="product">
                <img src="https://images.unsplash.com/photo-1586790170083-2f9ceadc732d?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Produto 4">
                <div class="product-info">
                    <h3>Saia Plissada Clássica</h3>
                    <p>R$ 79,90</p>
                    <a href="#" class="btn">Comprar</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Sobre -->
    <section class="container">
        <div class="about">
            <div class="about-image">
                <img src="https://images.unsplash.com/photo-1566206091558-7f218b696731?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Sobre o brechó">
            </div>
            <div class="about-content">
                <h2>Nossa História</h2>
                <p>O Estilo Único nasceu da paixão por moda sustentável e peças com história. Acreditamos que cada peça de roupa tem uma história para contar e merece uma segunda chance.</p>
                <p>Nossa missão é promover um consumo consciente, oferecendo peças únicas e com qualidade, ao mesmo tempo em que reduzimos o impacto ambiental da indústria da moda.</p>
                <a href="#" class="btn">Saiba mais</a>
            </div>
        </div>
    </section>

    <!-- Newsletter -->
    <section class="newsletter">
        <div class="container">
            <h2>Fique por dentro das novidades</h2>
            <p>Cadastre-se para receber nossas promoções e lançamentos exclusivos</p>
            <form class="newsletter-form">
                <input type="email" placeholder="Seu melhor e-mail">
                <button type="submit">Assinar</button>
            </form>
        </div>
    </section>

    <!-- Rodapé -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Estilo Único</h3>
                    <p>Moda sustentável com peças únicas e cheias de história.</p>
                </div>
                <div class="footer-column">
                    <h3>Links Rápidos</h3>
                    <ul>
                        <li><a href="#">Sobre nós</a></li>
                        <li><a href="#">Nossa coleção</a></li>
                        <li><a href="#">Perguntas frequentes</a></li>
                        <li><a href="#">Política de trocas</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Categorias</h3>
                    <ul>
                        <li><a href="#">Feminino</a></li>
                        <li><a href="#">Masculino</a></li>
                        <li><a href="#">Acessórios</a></li>
                        <li><a href="#">Calçados</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Contato</h3>
                    <ul>
                        <li>Rua das Flores, 123 - Centro</li>
                        <li>São Paulo - SP</li>
                        <li>contato@estilounico.com</li>
                        <li>(11) 99999-9999</li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Estilo Único - Todos os direitos reservados</p>
            </div>
        </div>
    </footer>

    <!-- Ícones do Font Awesome -->
    <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</body>
</html>
