# Escola da Nuvem - AWS Certification
Alguns projetos desenvolvidos durante o curso na Escola da Nuvem usando serviços AWS. Certificação AWS Cloud Practitioner

# Relógio Digital Cloud-Native.

O que eu aprendi: Neste projeto, aprendi a configurar permissões de buckets S3 e distribuir conteúdo via CDN para baixa latência.

Tecnologias: HTML5, CSS3, JS, AWS S3, CloudFront.

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black)

## 📂 Estrutura do Projeto

```text
├── index.html    # Estrutura principal e saudação
├── style.css     # Estilização e posicionamento do relógio
├── script.js    # Lógica do relógio em tempo real
└── README.md     # Documentação do projeto
```

---

# ☁️ AWS Cloud Cost Awareness Hub
Repositório focado na demonstração de conceitos de Custo vs. Benefício da nuvem AWS em comparação a infraestruturas On-premises, utilizando uma abordagem lúdica com memes e automação de site estático.

## 🎯 Objetivo do Projeto
Este projeto simula a hospedagem de uma landing page informativa sobre FinOps e Provisionamento na AWS. O diferencial técnico é a implementação de uma página de erro customizada (error.html) integrada ao Amazon CloudFront.

📂 Arquitetura de Arquivos
``` text
├── /digital-clock             # Projeto do Relógio
│   ├── index.html
│   ├── style.css
│   └── script.js
├── /aws-cost-awareness        # Projeto de Custo AWS (Memes)
│   ├── index.html             # Página principal destacando a economia da AWS.
│   ├── error.html             # Página 404 customizada
│   ├── meme.jpg               # Meme: AWS vs On-premises
│   └── memeerro.jpg           # Meme: Provisionamento de baixo custo
```



error.html: Página personalizada de "Erro 404" para uma melhor experiência do usuário.

meme.jpg: Comparativo visual entre AWS e On-premises.

memeerro.jpg: Meme focado em provisionamento de baixo custo.

## ⚙️ Implementação na AWS

Para reproduzir este projeto, utilizei:

Amazon S3: Hospedagem dos arquivos estáticos com permissões de leitura pública.

Error Document: Configuração do S3 para redirecionar erros para o error.html.

CloudFront: Distribuição global para reduzir latência e forçar HTTPS.

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Amazon CloudFront](https://img.shields.io/badge/Amazon%20CloudFront-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
