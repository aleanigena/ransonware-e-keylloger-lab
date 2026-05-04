<div align="center">

<h1>🛡️ Malware Simulation Lab (Python)</h1>

<p>
Simulação educacional de comportamentos de malware em ambiente controlado,
com foco em aprendizado prático e defesa cibernética.
</p>

</div>

<hr>

<h2>📌 Visão Geral</h2>

<p>
Este projeto demonstra, de forma <strong>segura e ética</strong>, o funcionamento de técnicas utilizadas por malwares,
utilizando scripts em Python executados <strong>exclusivamente em ambiente controlado</strong>.
</p>

<p>
O objetivo não é criar malware real, mas sim simular comportamentos para fins educacionais,
análise técnica e desenvolvimento de estratégias de defesa.
</p>

<hr>

<h2>🎯 Objetivos de Aprendizagem</h2>

<ul>
<li>Compreender o funcionamento de Ransomware</li>
<li>Entender conceitos de captura de dados (Keylogger simulado)</li>
<li>Aplicar criptografia simétrica na prática</li>
<li>Simular cenários de ataque de forma controlada</li>
<li>Estudar estratégias de defesa e prevenção</li>
<li>Documentar experimentos técnicos</li>
</ul>

<hr>

<h2>📁 Estrutura do Projeto</h2>

<pre>
malware-simulation-python/
│
├── ransomware_sim/
│   ├── encrypt.py
│   ├── decrypt.py
│   └── test_files/
│
├── event_logger_sim/
│   └── logger.py
│
├── docs/
│   └── defesa.md
│
├── images/
│
└── README.md
</pre>

<hr>

<h2>🔐 Ransomware Simulation</h2>

<h3>📖 Descrição</h3>

<ul>
<li>Criptografia de arquivos de teste</li>
<li>Uso de chave simétrica</li>
<li>Descriptografia controlada</li>
</ul>

<h3>⚙️ Tecnologias</h3>

<ul>
<li>Python 3</li>
<li>Biblioteca <code>cryptography</code></li>
</ul>

<h3>▶️ Execução</h3>

<pre><code>pip install cryptography
python encrypt.py
</code></pre>

<p>Para descriptografar:</p>

<pre><code>python decrypt.py
</code></pre>

<h3>⚠️ Aviso</h3>

<ul>
<li>Utilizar apenas arquivos na pasta <code>test_files/</code></li>
<li>Não executar em diretórios pessoais ou do sistema</li>
</ul>

<hr>

<h2>⌨️ Event Logger Simulation</h2>

<h3>📖 Descrição</h3>

<p>
Simulação de captura de entrada de dados dentro de um ambiente controlado,
sem acesso ao sistema operacional.
</p>

<h3>▶️ Execução</h3>

<pre><code>python logger.py
</code></pre>

<p>Saída gerada em:</p>

<pre><code>log.txt
</code></pre>

<h3>🔒 Segurança</h3>

<ul>
<li>Não realiza captura global de teclado</li>
<li>Não acessa processos do sistema</li>
<li>Totalmente transparente e controlado</li>
</ul>

<hr>

<h2>🛡️ Defesa e Prevenção</h2>

<h3>🔐 Contra Ransomware</h3>

<ul>
<li>Backups offline</li>
<li>Atualizações constantes</li>
<li>Controle de permissões</li>
<li>Uso de antivírus e EDR</li>
</ul>

<h3>⌨️ Contra Keyloggers</h3>

<ul>
<li>Evitar softwares desconhecidos</li>
<li>Uso de autenticação 2FA</li>
<li>Monitoramento de processos</li>
</ul>

<h3>🧪 Técnicas Avançadas</h3>

<ul>
<li>Sandbox (máquinas virtuais)</li>
<li>Análise comportamental</li>
<li>Monitoramento de rede</li>
</ul>

<hr>

<h2>📊 Resultados e Observações</h2>

<ul>
<li>Criptografia impacta diretamente a disponibilidade dos dados</li>
<li>Simulação de logging demonstra riscos de exposição de informação</li>
<li>Vulnerabilidades simples podem ser exploradas</li>
<li>Defesa em camadas é essencial</li>
</ul>

<hr>

<h2>📸 Demonstrações</h2>

<p>
Consulte a pasta <code>/images</code> para capturas de tela do projeto em execução.
</p>

<hr>

<h2>⚖️ Considerações Éticas</h2>

<p>
Este projeto foi desenvolvido exclusivamente para fins educacionais.
</p>

<ul>
<li>Não utilizar para atividades maliciosas</li>
<li>Não executar em ambientes não autorizados</li>
<li>Respeitar privacidade e segurança</li>
</ul>

<hr>

<h2>🚀 Possíveis Melhorias</h2>

<ul>
<li>Interface gráfica (GUI)</li>
<li>Logs estruturados (JSON)</li>
<li>Simulação de detecção por antivírus</li>
<li>Dashboard de monitoramento</li>
</ul>

<hr>

<h2>👨‍💻 Autor</h2>

<p>
Projeto desenvolvido para estudo prático em cibersegurança e portfólio técnico.
</p>

<hr>

<h2>📜 Licença</h2>

<p>
Recomendado uso da licença MIT.
</p>

<hr>

<h2>⭐ Conclusão</h2>

<p>
Este laboratório demonstra, de forma prática, como ameaças digitais operam,
como podem ser simuladas com segurança e como podem ser mitigadas.
</p>

<p>
A combinação entre prática e análise crítica é essencial na segurança da informação.
</p>
