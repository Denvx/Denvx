<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=30&duration=3500&pause=800&color=7AA2F7&center=true&vCenter=true&width=640&lines=Denver+Oliveira;Desenvolvedor+Back-end;Sistemas+reais+em+produ%C3%A7%C3%A3o" alt="Denver Oliveira" />

**Desenvolvedor Back-end Júnior** · Técnico em Desenvolvimento de Sistemas (SENAI) · Engenharia de Software (UNIFAN)

Crio sistemas que resolvem problemas reais e coloco eles no ar, do banco de dados ao servidor.

<br>

<a href="https://www.linkedin.com/in/denver-oliveira-2857aa363/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="mailto:denver.o.dev@gmail.com"><img src="https://img.shields.io/badge/Email-1a1b27?style=flat-square&logo=gmail&logoColor=white" /></a>
<a href="https://aerjonline.com.br"><img src="https://img.shields.io/badge/AERJ-no%20ar-7AA2F7?style=flat-square" /></a>
<a href="https://agendabarberonline.com.br"><img src="https://img.shields.io/badge/Agenda%20Barber-no%20ar-7AA2F7?style=flat-square" /></a>

</div>

<br>

## Sobre

Sou técnico em Desenvolvimento de Sistemas pelo SENAI e curso Engenharia de Software na UNIFAN. Meu foco é o back-end: APIs REST, regras de negócio, autenticação, pagamentos, banco de dados e integração entre serviços.

Hoje mantenho sistemas que pessoas usam de verdade: uma plataforma de transporte universitário que organiza centenas de estudantes por dia, um SaaS de agendamento para barbearias e uma loja virtual. Em todos eles eu cuido do produto inteiro, do modelo de dados ao deploy, e parte deles roda num servidor que eu mesmo montei e administro em casa.

Gosto de entender o problema antes de escrever código, e de estruturar o sistema para que ele continue fácil de manter quando crescer.

<br>

## Projetos no ar

<table>
  <tr>
    <td>
      <h3>AERJ · Gestão de transporte universitário</h3>
      <p>
        Plataforma da Associação de Estudantes de Riachão do Jacuípe que substituiu o controle em planilhas.
        Reúne estudantes e administradores e distribui automaticamente de 500 a 800 alunos nas rotas,
        em 3 turnos e 2 cidades, respeitando a capacidade de cada veículo e as restrições operacionais.
      </p>
      <p>
        API em <b>Java/Spring Boot</b> com as regras de negócio e pagamentos, motor de roteirização em <b>Python/Flask</b>
        e front-end em <b>Vue.js</b>. Cada serviço roda em seu próprio container, orquestrado com Docker Compose numa VPS Linux
        com HTTPS, firewall, fail2ban e banco isolado da internet.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" />
        <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
        <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
      </p>
      <a href="https://aerjonline.com.br"><b>aerjonline.com.br →</b></a>
    </td>
  </tr>
  <tr>
    <td>
      <h3>Agenda Barber · Agendamento online para barbearias</h3>
      <p>
        SaaS feito para o problema que toda barbearia conhece: cliente que marca e não aparece.
        O cliente agenda sozinho pelo link, escolhe barbeiro e horário e paga um sinal no Pix para confirmar.
        O sistema envia lembrete antes do horário e, quando alguém desmarca, oferece a vaga para a fila de espera.
        O dono acompanha tudo por um painel próprio.
      </p>
      <p>
        Aplicação em <b>Next.js</b> rodando em duas instâncias atrás de um <b>Nginx</b> como balanceador,
        <b>Redis</b> com um worker separado para tarefas em segundo plano e banco <b>PostgreSQL</b> no Supabase,
        tudo em Docker Compose no meu servidor de casa.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
        <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
      </p>
      <a href="https://agendabarberonline.com.br"><b>agendabarberonline.com.br →</b></a>
    </td>
  </tr>
  <tr>
    <td>
      <h3>Ellen Kakay · Loja virtual de moda fitness <sub><img src="https://img.shields.io/badge/em%20testes-E0AF68?style=flat-square" /></sub></h3>
      <p>
        E-commerce de uma loja de moda fitness feminina da Bahia. Catálogo com guia de medidas,
        checkout com Mercado Pago e desconto no Pix, cartão fidelidade, entrega local e lista VIP para lançamentos.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/Mercado%20Pago-00B1EA?style=flat-square&logo=mercadopago&logoColor=white" />
        <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" />
      </p>
      <a href="https://ellen-kakay.vercel.app"><b>ellen-kakay.vercel.app →</b></a>
    </td>
  </tr>
</table>

<br>

## Servidor próprio

Montei do zero um servidor em casa para hospedar meus sistemas, e é nele que roda o Agenda Barber.

- **Máquina:** Ryzen 5 3350G, 12 GB de RAM e 465 GB de disco, com Ubuntu Server LTS, IP fixo na rede local e disco em LVM.
- **Aplicações:** cada sistema fica em `/srv/apps`, com seus serviços em containers Docker Compose que reiniciam sozinhos se a máquina cair.
- **Acesso externo sem abrir porta no roteador:** os sistemas e o SSH saem para a internet por túnel reverso, com HTTPS na ponta.
- **Segurança:** login SSH só por chave, sem senha nem root, firewall com UFW, fail2ban, filtro de bots no Nginx, cabeçalhos de segurança (HSTS, CSP) e banco sem exposição externa.

Foi aqui que aprendi na prática o que é rede, DNS, proxy reverso e depurar container que não sobe.

<br>

## Com o que trabalho

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,python,flask,nextjs,vue,mysql,postgres,redis,docker,nginx,linux&theme=dark" />
</p>

| Área | No dia a dia |
| --- | --- |
| **Back-end** | Java + Spring Boot, Python + Flask, Next.js |
| **Dados** | MySQL, PostgreSQL (Supabase), Redis |
| **Infra** | Docker Compose, Nginx, Linux, túneis reversos |
| **Front-end** | Vue.js, Next.js |
| **Integrações** | Mercado Pago e Pix, Firebase |

<br>

## Formação

| Curso | Instituição | Período |
| --- | --- | --- |
| **Engenharia de Software** | UNIFAN · Feira de Santana | Ago/2026 – em andamento |
| **Técnico em Desenvolvimento de Sistemas** | SENAI | Ago/2024 – Jul/2026 · concluído |

<br>

## Estudando agora

Arquitetura de software · Testes automatizados · Segurança de APIs

<br>

## Estatísticas

<p>
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Denvx&show_icons=true&theme=tokyonight&hide_border=true&hide_title=true" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Denvx&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />
</p>

<br>

## O que procuro

Uma vaga de **Desenvolvedor Back-end Júnior** em um time que mantenha sistemas em produção, onde eu possa contribuir com APIs, regras de negócio, banco de dados e integrações, e aprender com quem tem mais estrada.

Também desenvolvo sistemas sob medida para pequenos negócios. Para conversar, me chama no [LinkedIn](https://www.linkedin.com/in/denver-oliveira-2857aa363/) ou em **denver.o.dev@gmail.com**.
