<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LUFF TECH - Manutenção em PC's e Notebook's</title>
    <!-- Removendo link externo do CSS e adicionando estilos inline -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
            line-height: 1.6;
            color: #333;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        .header {
            background-color: #004a8f;
            padding: 20px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            color: white;
        }

        .logo-icon {
            background-color: white;
            color: #004a8f;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 8px;
            font-weight: 800;
            font-size: 18px;
        }

        .logo-text {
            font-size: 24px;
            font-weight: 700;
        }

        .logo-tech {
            font-weight: 400;
        }

        .nav {
            display: flex;
            align-items: center;
            gap: 30px;
        }

        .nav-link {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: opacity 0.3s;
        }

        .nav-link:hover {
            opacity: 0.8;
        }

        .btn-chat {
            background-color: #7fff00;
            color: #004a8f;
            padding: 10px 20px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: 600;
            transition: transform 0.2s;
        }

        .btn-chat:hover {
            transform: translateY(-2px);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #e3f2fd 0%, #bbdefb 100%);
            padding: 80px 0;
        }

        .hero-content {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 60px;
        }

        .hero-text {
            flex: 1;
        }

        .hero-title {
            font-size: 56px;
            font-weight: 800;
            line-height: 1.1;
            margin-bottom: 20px;
            color: #1a1a1a;
        }

        .hero-highlight {
            color: #2196f3;
        }

        .hero-description {
            font-size: 18px;
            color: #555;
            margin-bottom: 30px;
            line-height: 1.6;
        }

        .btn-primary {
            display: inline-block;
            background-color: #2196f3;
            color: white;
            padding: 15px 35px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            font-size: 16px;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(33, 150, 243, 0.3);
        }

        .btn-primary:hover {
            background-color: #1976d2;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(33, 150, 243, 0.4);
        }

        .hero-image {
            flex: 1;
            max-width: 500px;
        }

        .hero-image img {
            width: 100%;
            height: auto;
            border-radius: 12px;
        }

        /* Services Section */
        .services {
            padding: 80px 0;
            background-color: white;
        }

        .section-title {
            text-align: center;
            font-size: 42px;
            font-weight: 700;
            color: #2196f3;
            margin-bottom: 10px;
        }

        .section-subtitle {
            text-align: center;
            font-size: 18px;
            color: #666;
            margin-bottom: 50px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-image {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }

        .service-title {
            font-size: 24px;
            font-weight: 700;
            color: #2196f3;
            padding: 20px 20px 10px;
        }

        .service-description {
            font-size: 16px;
            color: #666;
            padding: 0 20px 20px;
            line-height: 1.6;
        }

        /* Brands Section */
        .brands {
            padding: 60px 0;
            background-color: #f8f9fa;
        }

        .brands-title {
            text-align: center;
            font-size: 32px;
            font-weight: 700;
            color: #2196f3;
            margin-bottom: 40px;
        }

        .brands-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 30px;
            align-items: center;
            justify-items: center;
        }

        .brand-logo {
            max-width: 120px;
            height: auto;
            filter: grayscale(100%);
            opacity: 0.7;
            transition: all 0.3s;
        }

        .brand-logo:hover {
            filter: grayscale(0%);
            opacity: 1;
        }

        /* About Section */
        .about {
            padding: 80px 0;
            background-color: white;
        }

        .about-content {
            display: flex;
            align-items: center;
            gap: 60px;
        }

        .about-image {
            flex: 1;
            max-width: 400px;
        }

        .about-image img {
            width: 100%;
            height: auto;
            border-radius: 12px;
        }

        .about-text {
            flex: 1;
        }

        .about-title {
            font-size: 42px;
            font-weight: 700;
            color: #1a1a1a;
            margin-bottom: 30px;
        }

        .about-paragraph {
            font-size: 16px;
            color: #555;
            margin-bottom: 20px;
            line-height: 1.8;
        }

        /* Contact Section */
        .contact {
            padding: 80px 0;
            background-color: #f8f9fa;
        }

        .contact-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 40px;
            margin-top: 40px;
        }

        .contact-info {
            background-color: #2196f3;
            color: white;
            padding: 40px;
            border-radius: 12px;
        }

        .contact-info-title {
            font-size: 32px;
            font-weight: 700;
            margin-bottom: 30px;
            line-height: 1.2;
        }

        .contact-details {
            margin-bottom: 40px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 15px;
            font-size: 16px;
        }

        .contact-icon {
            font-size: 20px;
        }

        .contact-devices {
            display: flex;
            gap: 20px;
            margin-top: 40px;
        }

        .device-icon {
            font-size: 48px;
        }

        .contact-form {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .form-input,
        .form-textarea {
            padding: 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            font-family: inherit;
            background-color: #e8e8e8;
            transition: border-color 0.3s;
        }

        .form-input:focus,
        .form-textarea:focus {
            outline: none;
            border-color: #2196f3;
            background-color: white;
        }

        .form-textarea {
            resize: vertical;
            min-height: 100px;
        }

        .btn-submit {
            background-color: #2196f3;
            color: white;
            padding: 15px 35px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            align-self: flex-start;
        }

        .btn-submit:hover {
            background-color: #1976d2;
            transform: translateY(-2px);
        }

        /* Testimonials Section */
        .testimonials {
            padding: 80px 0;
            background-color: white;
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .testimonial-card {
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
        }

        .testimonial-text {
            font-size: 18px;
            font-style: italic;
            color: #333;
            margin-bottom: 20px;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: #e0e0e0;
        }

        .author-name {
            font-weight: 600;
            color: #333;
        }

        .author-role {
            font-size: 14px;
            color: #666;
        }

        /* Footer */
        .footer {
            background-color: #004a8f;
            color: white;
            padding: 60px 0 20px;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            margin-bottom: 40px;
        }

        .footer-title {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 20px;
        }

        .footer-info p {
            margin-bottom: 10px;
        }

        .footer-social {
            text-align: right;
        }

        .social-link {
            color: white;
            text-decoration: none;
            font-size: 18px;
            font-weight: 600;
            display: block;
            margin-bottom: 15px;
        }

        .social-icons {
            display: flex;
            align-items: center;
            gap: 10px;
            justify-content: flex-end;
        }

        .social-icon {
            font-size: 24px;
            text-decoration: none;
        }

        .social-handle {
            font-size: 16px;
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
            font-size: 14px;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 20px;
            }

            .nav {
                flex-direction: column;
                gap: 15px;
            }

            .hero-content {
                flex-direction: column;
                text-align: center;
            }

            .hero-title {
                font-size: 40px;
            }

            .about-content {
                flex-direction: column;
            }

            .contact-content {
                grid-template-columns: 1fr;
            }

            .footer-content {
                flex-direction: column;
                gap: 30px;
            }

            .footer-social {
                text-align: left;
            }

            .social-icons {
                justify-content: flex-start;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">LT</div>
                    <span class="logo-text">LUFF <span class="logo-tech">TECH</span></span>
                </div>
                <nav class="nav">
                    <a href="#inicio" class="nav-link">Início</a>
                    <a href="#servicos" class="nav-link">Serviços</a>
                    <a href="#contato" class="nav-link">Contato</a>
                    <a href="#contato" class="btn-chat">Iniciar chat</a>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1 class="hero-title">
                        Manutenção<br>
                        em PC's e<br>
                        <span class="hero-highlight">Notebook's</span>.
                    </h1>
                    <p class="hero-description">
                        Trabalhamos com manutenções em geral,<br>
                        desde o conforto da sua casa, na sua empresa.
                    </p>
                    <a href="#contato" class="btn-primary">ENTRAR EM CONTATO</a>
                </div>
                <div class="hero-image">
                    <img src="public/team-of-technicians-working-on-computers-illustrat.jpg" alt="Equipe de técnicos trabalhando">
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="servicos" class="services">
        <div class="container">
            <h2 class="section-title">Serviços</h2>
            <p class="section-subtitle">Tudo que você precisa para seu PC/Notebook.</p>
            
            <div class="services-grid">
                <div class="service-card">
                    <img src="public/computer-cleaning-maintenance-hardware.jpg" alt="Limpeza de computador" class="service-image">
                    <h3 class="service-title">Limpeza</h3>
                    <p class="service-description">
                        Limpeza em geral da sua máquina, melhorando desempenho e aumentando a vida útil.
                    </p>
                </div>
                
                <div class="service-card">
                    <img src="public/computer-hardware-upgrade-ram-memory-installation.jpg" alt="Montagem e Upgrade" class="service-image">
                    <h3 class="service-title">Montagem e Upgrade</h3>
                    <p class="service-description">
                        Montamos seu PC gamer, com segurança e qualidade. Fazemos Upgrade na sua máquina.
                    </p>
                </div>
                
                <div class="service-card">
                    <img src="public/laptop-computer-programming-code-screen-purple-lig.jpg" alt="Formatação" class="service-image">
                    <h3 class="service-title">Formatação</h3>
                    <p class="service-description">
                        Formatamos seu PC/Notebook, deixando sua máquina mais leve e funcional, sem perder seus dados.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Brands Section -->
    <section class="brands">
        <div class="container">
            <h2 class="brands-title">ATENDEMOS TODAS AS MARCAS!</h2>
            <div class="brands-grid">
                <img src="public/asus-logo.jpg" alt="ASUS" class="brand-logo">
                <img src="public/positivo-logo.jpg" alt="Positivo" class="brand-logo">
                <img src="public/cooler-master-logo.jpg" alt="Cooler Master" class="brand-logo">
                <img src="public/amd-logo.jpg" alt="AMD" class="brand-logo">
                <img src="public/intel-logo.jpg" alt="Intel" class="brand-logo">
                <img src="public/lenovo-logo.jpg" alt="Lenovo" class="brand-logo">
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about">
        <div class="container">
            <div class="about-content">
                <div class="about-image">
                    <img src="public/technicians-working-with-gears-illustration.jpg" alt="Técnicos trabalhando">
                </div>
                <div class="about-text">
                    <h2 class="about-title">Quem somos?</h2>
                    <p class="about-paragraph">
                        Somos uma empresa especializada em manutenção e reparo de computadores e notebooks, dedicada a oferecer soluções rápidas, seguras e eficientes. Nossa missão é garantir que seus equipamentos funcionem sempre com o máximo desempenho, para que você não precise se preocupar com problemas técnicos. Seja para uso pessoal ou empresarial, estamos aqui para ajudar.
                    </p>
                    <p class="about-paragraph">
                        Nosso trabalho vai desde a formatação e limpeza completa de máquinas até a montagem de PCs gamers personalizados, sempre com foco em desempenho, segurança e satisfação total do cliente.
                    </p>
                    <p class="about-paragraph">
                        Com uma equipe técnica experiente e apaixonada por tecnologia, atendemos em cada equipamento com atenção especial. Por isso, oferecemos serviços de qualidade, com garantia e o melhor resultado para você e para o seu negócio.
                    </p>
                    <p class="about-paragraph">
                        Valorizamos a transparência e a confiança, por isso mantemos você sempre informado sobre o andamento dos serviços, com orçamentos claros e verdade, de forma prática e confiável, direto na sua casa ou empresa.
                    </p>
                    <a href="#contato" class="btn-primary">ENTRAR EM CONTATO</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contato" class="contact">
        <div class="container">
            <h2 class="section-title">Contato</h2>
            
            <div class="contact-content">
                <div class="contact-info">
                    <h3 class="contact-info-title">Entre em<br>contato.</h3>
                    
                    <div class="contact-details">
                        <div class="contact-item">
                            <span class="contact-icon">📞</span>
                            <span>(73) 99986-5047</span>
                        </div>
                        <div class="contact-item">
                            <span class="contact-icon">📞</span>
                            <span>(73) 99335-9823</span>
                        </div>
                        <div class="contact-item">
                            <span class="contact-icon">👤</span>
                            <span>lufftech</span>
                        </div>
                        <div class="contact-item">
                            <span class="contact-icon">✉️</span>
                            <span>lufftechdigital@gmail.com</span>
                        </div>
                    </div>
                    
                    <div class="contact-devices">
                        <div class="device-icon">💻</div>
                        <div class="device-icon">🖥️</div>
                    </div>
                </div>
                
                <form class="contact-form">
                    <input type="text" placeholder="Empresa/Pessoa Física" class="form-input" required>
                    <input type="text" placeholder="Nome" class="form-input" required>
                    <input type="email" placeholder="E-mail" class="form-input" required>
                    <input type="tel" placeholder="Telefone" class="form-input" required>
                    <textarea placeholder="Mensagem" class="form-textarea" rows="4" required></textarea>
                    <button type="submit" class="btn-submit">Enviar</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials">
        <div class="container">
            <h2 class="section-title">Opiniões.</h2>
            
            <div class="testimonials-grid">
                <div class="testimonial-card">
                    <p class="testimonial-text">"A terrific piece of praise"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar"></div>
                        <div>
                            <div class="author-name">Name</div>
                            <div class="author-role">Role/Location</div>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <p class="testimonial-text">"A fantastic bit of feedback"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar"></div>
                        <div>
                            <div class="author-name">Name</div>
                            <div class="author-role">Role/Location</div>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <p class="testimonial-text">"A genuinely glowing review"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar"></div>
                        <div>
                            <div class="author-name">Name</div>
                            <div class="author-role">Role/Location</div>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <p class="testimonial-text">"A terrific piece of praise"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar"></div>
                        <div>
                            <div class="author-name">Name</div>
                            <div class="author-role">Role/Location</div>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <p class="testimonial-text">"A fantastic bit of feedback"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar"></div>
                        <div>
                            <div class="author-name">Name</div>
                            <div class="author-role">Role/Location</div>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <p class="testimonial-text">"A genuinely glowing review"</p>
                    <div class="testimonial-author">
                        <div class="author-avatar"></div>
                        <div>
                            <div class="author-name">Name</div>
                            <div class="author-role">Role/Location</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-info">
                    <h3 class="footer-title">Contato</h3>
                    <p>(73) 99986-5047</p>
                    <p>(73) 99335-9823</p>
                    <p>lufftechdigital@gmail.com</p>
                </div>
                
                <div class="footer-social">
                    <a href="#" class="social-link">Siga no Instagram</a>
                    <div class="social-icons">
                        <a href="#" class="social-icon">📷</a>
                        <span class="social-handle">@lufftech</span>
                    </div>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>© 2025 LUFF TECH. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>
</body>
</html>
