# noir-ink-studio
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NOIR INK STUDIO — Arte em Pele</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  :root {
    --black: #0a0a0a;
    --dark: #1a1a1a;
    --gray-dark: #2a2a2a;
    --gray: #4a4a4a;
    --gray-light: #8a8a8a;
    --off-white: #e8e8e8;
    --white: #f5f5f5;
  }
  html { scroll-behavior: smooth; }
  body {
    font-family: 'Inter', sans-serif;
    background: var(--black);
    color: var(--off-white);
    line-height: 1.6;
    overflow-x: hidden;
  }
  h1, h2, h3, h4 { font-family: 'Cormorant Garamond', serif; font-weight: 400; letter-spacing: 1px; }

  /* HEADER */
  header {
    position: fixed; top: 0; width: 100%; z-index: 1000;
    background: rgba(10,10,10,0.85); backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--gray-dark);
    padding: 1.2rem 3rem;
    display: flex; justify-content: space-between; align-items: center;
  }
  .logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.8rem; letter-spacing: 6px; font-weight: 600;
    color: var(--white);
  }
  .logo span { color: var(--gray-light); font-weight: 300; }
  nav ul { display: flex; gap: 2.5rem; list-style: none; }
  nav a {
    color: var(--off-white); text-decoration: none; font-size: 0.85rem;
    letter-spacing: 2px; text-transform: uppercase; font-weight: 400;
    transition: color 0.3s; position: relative;
  }
  nav a:hover { color: var(--white); }
  nav a::after {
    content: ''; position: absolute; bottom: -5px; left: 0;
    width: 0; height: 1px; background: var(--white); transition: width 0.3s;
  }
  nav a:hover::after { width: 100%; }
  .menu-toggle { display: none; background: none; border: none; color: var(--white); font-size: 1.5rem; cursor: pointer; }

  /* HERO */
  .hero {
    height: 100vh; display: flex; align-items: center; justify-content: center;
    background: linear-gradient(rgba(10,10,10,0.7), rgba(10,10,10,0.85)),
                url('https://images.unsplash.com/photo-1565058379802-bbe93b2f703a?w=1600') center/cover;
    text-align: center; position: relative;
  }
  .hero-content { max-width: 800px; padding: 0 2rem; }
  .hero h1 {
    font-size: clamp(2.5rem, 6vw, 5rem);
    font-weight: 300; letter-spacing: 8px; margin-bottom: 1.5rem;
    text-transform: uppercase;
  }
  .hero p {
    font-size: 1.1rem; color: var(--gray-light);
    letter-spacing: 3px; text-transform: uppercase; margin-bottom: 2.5rem;
  }
  .hero-line {
    width: 60px; height: 1px; background: var(--white);
    margin: 0 auto 2rem;
  }
  .btn {
    display: inline-block; padding: 1rem 2.5rem;
    border: 1px solid var(--white); color: var(--white);
    text-decoration: none; letter-spacing: 3px;
    text-transform: uppercase; font-size: 0.8rem;
    transition: all 0.3s; background: transparent; cursor: pointer;
  }
  .btn:hover { background: var(--white); color: var(--black); }
  .btn-filled { background: var(--white); color: var(--black); }
  .btn-filled:hover { background: transparent; color: var(--white); }

  /* SECTIONS */
  section { padding: 6rem 3rem; }
  .section-title {
    text-align: center; margin-bottom: 4rem;
  }
  .section-title span {
    display: block; font-size: 0.8rem; letter-spacing: 4px;
    color: var(--gray-light); text-transform: uppercase; margin-bottom: 1rem;
  }
  .section-title h2 {
    font-size: clamp(2rem, 4vw, 3.5rem);
    letter-spacing: 4px; text-transform: uppercase;
  }
  .section-divider {
    width: 40px; height: 1px; background: var(--gray-light);
    margin: 1.5rem auto 0;
  }

  /* STUDIO */
  .studio { background: var(--dark); }
  .studio-grid {
    max-width: 1200px; margin: 0 auto;
    display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center;
  }
  .studio-img {
    width: 100%; height: 500px; object-fit: cover;
    filter: grayscale(100%); transition: filter 0.5s;
  }
  .studio-img:hover { filter: grayscale(50%); }
  .studio-text h3 {
    font-size: 2.5rem; margin-bottom: 1.5rem; letter-spacing: 2px;
  }
  .studio-text p {
    color: var(--gray-light); margin-bottom: 1.2rem;
    font-size: 0.95rem; line-height: 1.9;
  }

  /* GALLERY */
  .gallery-grid {
    max-width: 1400px; margin: 0 auto;
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem;
  }
  .gallery-item {
    overflow: hidden; position: relative; cursor: pointer;
    aspect-ratio: 1/1;
  }
  .gallery-item img {
    width: 100%; height: 100%; object-fit: cover;
    filter: grayscale(100%); transition: all 0.5s;
  }
  .gallery-item:hover img { filter: grayscale(0%); transform: scale(1.05); }
  .gallery-item::after {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(transparent 60%, rgba(10,10,10,0.8));
    opacity: 0; transition: opacity 0.3s;
  }
  .gallery-item:hover::after { opacity: 1; }

  /* TABS - HISTÓRIA */
  .history { background: var(--dark); }
  .tabs {
    max-width: 1100px; margin: 0 auto;
  }
  .tab-nav {
    display: flex; justify-content: center; gap: 3rem;
    margin-bottom: 3rem; flex-wrap: wrap;
    border-bottom: 1px solid var(--gray-dark); padding-bottom: 1.5rem;
  }
  .tab-btn {
    background: none; border: none; color: var(--gray-light);
    font-size: 0.85rem; letter-spacing: 3px; text-transform: uppercase;
    cursor: pointer; padding: 0.5rem 0; position: relative;
    transition: color 0.3s; font-family: inherit;
  }
  .tab-btn.active { color: var(--white); }
  .tab-btn::after {
    content: ''; position: absolute; bottom: -1.5rem; left: 0;
    width: 0; height: 1px; background: var(--white); transition: width 0.3s;
  }
  .tab-btn.active::after { width: 100%; }
  .tab-content { display: none; animation: fadeIn 0.5s; }
  .tab-content.active { display: block; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  .tab-content p {
    color: var(--gray-light); max-width: 800px; margin: 0 auto 1.2rem;
    text-align: center; font-size: 1rem; line-height: 1.9;
  }
  .timeline {
    max-width: 800px; margin: 3rem auto 0;
    border-left: 1px solid var(--gray); padding-left: 2rem;
  }
  .timeline-item { margin-bottom: 2.5rem; position: relative; }
  .timeline-item::before {
    content: ''; position: absolute; left: -2.4rem; top: 0.5rem;
    width: 10px; height: 10px; background: var(--white); border-radius: 50%;
  }
  .timeline-item h4 {
    font-size: 1.5rem; color: var(--white); margin-bottom: 0.5rem;
  }
  .timeline-item p { color: var(--gray-light); text-align: left; font-size: 0.95rem; }

  /* BENEFITS */
  .benefits-grid {
    max-width: 1200px; margin: 0 auto;
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 2rem;
  }
  .benefit-card {
    background: var(--dark); padding: 3rem 2rem;
    border: 1px solid var(--gray-dark); text-align: center;
    transition: all 0.3s;
  }
  .benefit-card:hover {
    border-color: var(--white); transform: translateY(-5px);
  }
  .benefit-icon {
    font-size: 2.5rem; margin-bottom: 1.5rem; color: var(--white);
  }
  .benefit-card h4 {
    font-size: 1.5rem; margin-bottom: 1rem; letter-spacing: 2px;
  }
  .benefit-card p { color: var(--gray-light); font-size: 0.9rem; line-height: 1.8; }

  /* SCHEDULING */
  .scheduling { background: var(--dark); }
  .schedule-container {
    max-width: 900px; margin: 0 auto;
    display: grid; grid-template-columns: 1fr 1fr; gap: 4rem;
  }
  .schedule-info h3 {
    font-size: 2rem; margin-bottom: 1.5rem; letter-spacing: 2px;
  }
  .schedule-info p {
    color: var(--gray-light); margin-bottom: 1rem; font-size: 0.95rem;
  }
  .info-item {
    display: flex; align-items: center; gap: 1rem;
    margin-bottom: 1.2rem; padding: 1rem 0;
    border-bottom: 1px solid var(--gray-dark);
  }
  .info-item strong {
    color: var(--white); letter-spacing: 2px; font-size: 0.8rem;
    text-transform: uppercase; min-width: 100px;
  }
  .info-item span { color: var(--gray-light); font-size: 0.9rem; }
  form { display: flex; flex-direction: column; gap: 1.2rem; }
  form label {
    font-size: 0.75rem; letter-spacing: 2px;
    text-transform: uppercase; color: var(--gray-light);
  }
  form input, form select, form textarea {
    background: var(--black); border: 1px solid var(--gray-dark);
    color: var(--white); padding: 1rem; font-family: inherit;
    font-size: 0.9rem; transition: border 0.3s;
  }
  form input:focus, form select:focus, form textarea:focus {
    outline: none; border-color: var(--white);
  }
  form textarea { resize: vertical; min-height: 100px; }

  /* FOOTER */
  footer {
    background: var(--black); padding: 3rem;
    border-top: 1px solid var(--gray-dark); text-align: center;
  }
  footer .logo { margin-bottom: 1.5rem; }
  .social {
    display: flex; justify-content: center; gap: 2rem; margin: 2rem 0;
  }
  .social a {
    color: var(--gray-light); text-decoration: none;
    font-size: 0.8rem; letter-spacing: 2px; text-transform: uppercase;
    transition: color 0.3s;
  }
  .social a:hover { color: var(--white); }
  footer p { color: var(--gray); font-size: 0.8rem; letter-spacing: 1px; }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    header { padding: 1rem 1.5rem; }
    nav ul { display: none; position: absolute; top: 100%; left: 0; right: 0;
             background: var(--black); flex-direction: column; padding: 2rem;
             border-bottom: 1px solid var(--gray-dark); }
    nav ul.active { display: flex; }
    .menu-toggle { display: block; }
    section { padding: 4rem 1.5rem; }
    .studio-grid, .schedule-container { grid-template-columns: 1fr; gap: 2rem; }
    .gallery-grid { grid-template-columns: repeat(2, 1fr); }
    .benefits-grid { grid-template-columns: 1fr; }
    .tab-nav { gap: 1.5rem; }
  }
</style>
</head>
<body>

<header>
  <div class="logo">NOIR<span>INK</span></div>
  <button class="menu-toggle" onclick="document.querySelector('nav ul').classList.toggle('active')">☰</button>
  <nav>
    <ul>
      <li><a href="#home">Início</a></li>
      <li><a href="#studio">Studio</a></li>
      <li><a href="#galeria">Galeria</a></li>
      <li><a href="#historia">História</a></li>
      <li><a href="#beneficios">Benefícios</a></li>
      <li><a href="#agendamento">Agendar</a></li>
    </ul>
  </nav>
</header>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-content">
    <div class="hero-line"></div>
    <h1>Noir Ink Studio</h1>
    <p>Arte Contemporânea em Pele</p>
    <a href="#agendamento" class="btn">Agende sua Sessão</a>
  </div>
</section>

<!-- STUDIO -->
<section class="studio" id="studio">
  <div class="section-title">
    <span>Nosso Espaço</span>
    <h2>O Studio</h2>
    <div class="section-divider"></div>
  </div>
  <div class="studio-grid">
    <img src="https://images.unsplash.com/photo-1598371839696-5c5bb1c120e8?w=800" alt="Studio" class="studio-img">
    <div class="studio-text">
      <h3>Onde a arte encontra a pele</h3>
      <p>O <strong>Noir Ink Studio</strong> nasceu da paixão pela arte contemporânea e pela tatuagem autoral. Fundado em 2018, nosso espaço foi pensado para ser um refúgio criativo — um ambiente onde cada traço é pensado, cada ideia é ouvida e cada tatuagem se torna uma extensão única da sua história.</p>
      <p>Trabalhamos exclusivamente com estilos contemporâneos: <em>fine line, blackwork, geométrico, minimalismo e realismo em preto e cinza</em>. Nosso compromisso é com a excelência, higiene impecável e peças que atravessam o tempo.</p>
      <p>Localizado no coração da cidade, o studio conta com ambiente climatizado, equipamentos esterilizados em autoclave classe B e uma equipe certificada por anos de dedicação à arte.</p>
    </div>
  </div>
</section>

<!-- GALERIA -->
<section id="galeria">
  <div class="section-title">
    <span>Portfólio</span>
    <h2>Nossos Trabalhos</h2>
    <div class="section-divider"></div>
  </div>
  <div class="gallery-grid">
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1611501275019-9b5cdd9570a4?w=600" alt="Tatuagem 1"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1567158379-70d1e8e5c3c6?w=600" alt="Tatuagem 2"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1542727313-4f3e5b9480eb?w=600" alt="Tatuagem 3"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1590246814883-57c511e76623?w=600" alt="Tatuagem 4"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1562962260-0993d5b2b6a8?w=600" alt="Tatuagem 5"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1543059080-f9b1272213d5?w=600" alt="Tatuagem 6"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1581531266120-96014097e243?w=600" alt="Tatuagem 7"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?w=600" alt="Tatuagem 8"></div>
    <div class="gallery-item"><img src="https://images.unsplash.com/photo-1586296044518-1e48a34b2b85?w=600" alt="Tatuagem 9"></div>
  </div>
</section>

<!-- HISTÓRIA (TABS) -->
<section class="history" id="historia">
  <div class="section-title">
    <span>Conhecimento</span>
    <h2>A Arte de Tatuagem</h2>
    <div class="section-divider"></div>
  </div>
  <div class="tabs">
    <div class="tab-nav">
      <button class="tab-btn active" onclick="openTab(event, 'tab1')">História da Tatuagem</button>
      <button class="tab-btn" onclick="openTab(event, 'tab2')">História do Studio</button>
      <button class="tab-btn" onclick="openTab(event, 'tab3')">Benefícios</button>
    </div>

    <div id="tab1" class="tab-content active">
      <p>A tatuagem é uma das formas de expressão mais antigas da humanidade. Seus registros remontam a mais de 5.000 anos — Ötzi, o homem do gelo, encontrado nos Alpes, carregava mais de 60 tatuagens em seu corpo, datadas de 3.300 a.C.</p>
      <p>Ao longo dos séculos, a tatuagem atravessou civilizações: os egípcios a usavam como símbolo espiritual, os maoris da Nova Zelândia desenvolveram o <em>Tā moko</em>, uma linguagem visual de identidade e status. No ocidente, a arte ganhou força no século XVIII através dos navegadores e, a partir do século XX, tornou-se movimento artístico global.</p>
      <p>Hoje, a tatuagem contemporânea é arte pura — uma fusão de técnica, estética e narrativa pessoal que habita a pele como uma galeria viva.</p>
      <div class="timeline">
        <div class="timeline-item">
          <h4>3.300 a.C.</h4>
          <p>Primeiros registros em Ötzi, o homem do gelo.</p>
        </div>
        <div class="timeline-item">
          <h4>Século XVIII</h4>
          <p>Navegadores europeus trazem a tatuagem do Pacífico para o ocidente.</p>
        </div>
        <div class="timeline-item">
          <h4>1891</h4>
          <p>Samuel O'Reilly patenteia a primeira máquina elétrica de tatuagem.</p>
        </div>
        <div class="timeline-item">
          <h4>Século XXI</h4>
          <p>A tatuagem se consolida como arte contemporânea e expressão individual.</p>
        </div>
      </div>
    </div>

    <div id="tab2" class="tab-content">
      <p>O <strong>Noir Ink Studio</strong> nasceu em 2018, da vontade de três artistas que acreditavam que a tatuagem poderia ser mais do que decoração — poderia ser arte autoral.</p>
      <p>Iniciamos em um pequeno espaço de 30m², com uma única cadeira e muitos sonhos. Hoje, ocupamos um ambiente de 180m², contamos com cinco artistas especializados e já realizamos mais de 4.000 trabalhos.</p>
      <p>Nosso nome, <em>Noir</em>, é uma homenagem ao preto — a cor que define nossa estética, nossa identidade e nossa filosofia. Acreditamos que na simplicidade do preto e branco reside a força da arte atemporal.</p>
      <p>A cada ano, expandimos nossa linguagem: participamos de convenções internacionais, publicamos em revistas especializadas e formamos novos artistas através do nosso programa de residência.</p>
    </div>

    <div id="tab3" class="tab-content">
      <p>Tatuar-se vai muito além da estética. É um ato de <strong>autoconhecimento, cura e afirmação</strong>. Cada traço na pele carrega um significado que transcende o visual.</p>
      <p>Estudos em psicologia mostram que o processo de tatuagem pode auxiliar na ressignificação de experiências, no fortalecimento da autoestima e na construção da identidade. É um ritual — uma escolha consciente de marcar na pele aquilo que se deseja eternizar.</p>
      <p>Além dos benefícios emocionais, a tatuagem contemporânea é arte acessível: você carrega consigo uma galeria particular, uma obra que dialoga com quem você é — e com quem você está se tornando.</p>
    </div>
  </div>
</section>

<!-- BENEFÍCIOS -->
<section id="beneficios">
  <div class="section-title">
    <span>Por que se tatuar</span>
    <h2>Benefícios</h2>
    <div class="section-divider"></div>
  </div>
  <div class="benefits-grid">
    <div class="benefit-card">
      <div class="benefit-icon">✦</div>
      <h4>Autoexpressão</h4>
      <p>A tatuagem permite externalizar sentimentos, memórias e valores de forma única e permanente, fortalecendo sua identidade.</p>
    </div>
    <div class="benefit-card">
      <div class="benefit-icon">◈</div>
      <h4>Ressignificação</h4>
      <p>Muitas pessoas encontram na tatuagem uma forma de transformar experiências difíceis em arte — um ato de cura e superação.</p>
    </div>
    <div class="benefit-card">
      <div class="benefit-icon">◉</div>
      <h4>Arte Viva</h4>
      <p>Você carrega consigo uma obra de arte exclusiva, que evolui com seu corpo e conta sua história a cada olhar.</p>
    </div>
    <div class="benefit-card">
      <div class="benefit-icon">✧</div>
      <h4>Autoestima</h4>
      <p>O processo criativo e o resultado final elevam a confiança e a relação com o próprio corpo.</p>
    </div>
    <div class="benefit-card">
      <div class="benefit-icon">◆</div>
      <h4>Conexão</h4>
      <p>Tatuagens podem selar vínculos, homenagear pessoas e eternizar momentos que definem quem somos.</p>
    </div>
    <div class="benefit-card">
      <div class="benefit-icon">❖</div>
      <h4>Atitude</h4>
      <p>Decidir tatuar-se é um ato de coragem e autonomia — uma afirmação consciente da sua própria narrativa.</p>
    </div>
  </div>
</section>

<!-- AGENDAMENTO -->
<section class="scheduling" id="agendamento">
  <div class="section-title">
    <span>Contato</span>
    <h2>Agendamento & Orçamento</h2>
    <div class="section-divider"></div>
  </div>
  <div class="schedule-container">
    <div class="schedule-info">
      <h3>Vamos criar juntos</h3>
      <p>Para agendar sua sessão ou solicitar um orçamento, preencha o formulário ao lado ou entre em contato pelos canais abaixo. Respondemos em até 24 horas.</p>
      <div class="info-item"><strong>Horário</strong><span>Ter a Sáb — 11h às 20h</span></div>
      <div class="info-item"><strong>Telefone</strong><span>(11) 9 8765-4321</span></div>
      <div class="info-item"><strong>E-mail</strong><span>contato@noirink.com.br</span></div>
      <div class="info-item"><strong>Endereço</strong><span>Rua das Artes, 123 — Centro</span></div>
      <div class="info-item"><strong>Instagram</strong><span>@noirink.studio</span></div>
    </div>
    <form onsubmit="event.preventDefault(); alert('Solicitação enviada! Entraremos em contato em breve.'); this.reset();">
      <div>
        <label>Nome completo</label>
        <input type="text" required placeholder="Seu nome">
      </div>
      <div>
        <label>E-mail</label>
        <input type="email" required placeholder="seu@email.com">
      </div>
      <div>
        <label>Telefone</label>
        <input type="tel" required placeholder="(00) 00000-0000">
      </div>
      <div>
        <label>Tipo de solicitação</label>
        <select required>
          <option value="">Selecione...</option>
          <option>Agendamento de sessão</option>
          <option>Solicitar orçamento</option>
          <option>Cover-up / Reforma</option>
          <option>Dúvidas gerais</option>
        </select>
      </div>
      <div>
        <label>Descreva sua ideia</label>
        <textarea placeholder="Conte-nos sobre o projeto: estilo, tamanho, local do corpo, referências..."></textarea>
      </div>
      <button type="submit" class="btn btn-filled">Enviar Solicitação</button>
    </form>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="logo">NOIR<span>INK</span></div>
  <div class="social">
    <a href="#">Instagram</a>
    <a href="#">Facebook</a>
    <a href="#">WhatsApp</a>
  </div>
  <p>© 2026 Noir Ink Studio — Todos os direitos reservados.</p>
</footer>

<script>
  function openTab(evt, tabId) {
    document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    evt.currentTarget.classList.add('active');
  }
  // Fecha menu mobile ao clicar em link
  document.querySelectorAll('nav a').forEach(a => {
    a.addEventListener('click', () => document.querySelector('nav ul').classList.remove('active'));
  });
</script>

</body>
</html>
