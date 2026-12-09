<div align="center">

# 📸 Panorama: Reconhecimento Facial

### Login por reconhecimento facial para o controle de presença de um projeto social

![Python](https://img.shields.io/badge/Python_3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

> 🔒 **Código privado**: o sistema guarda dados biométricos e foi feito para um projeto social. Este repositório apresenta o projeto: problema, solução, arquitetura e telas. Posso demonstrar o código em entrevista.

</div>

---

## 📸 Telas

| Início | Cadastro de fotos |
|---|---|
| ![Início](assets/inicio.png) | ![Cadastro de fotos](assets/cadastro_fotos.png) |

| Login facial | Documentação da API |
|---|---|
| ![Login](assets/login.png) | ![Swagger](assets/swagger.png) |

---

## 🎯 Problema

O **Projeto Panorama**, de Piracicaba-SP, atende crianças e precisava registrar a entrada delas todos os dias. Listas em papel, cartões e senhas eram lentos, esquecidos ou trocados entre os alunos.

## 💡 Solução

Um sistema web em que cada aluno é cadastrado com algumas fotos e depois **entra só olhando para a câmera**. O reconhecimento roda no servidor, compara o rosto com os cadastrados em memória e responde em cerca de meio segundo, mesmo em computadores e conexões mais fracos.

---

## ⚡ Funcionalidades

- **Cadastro com captura guiada:** várias fotos por aluno pela webcam, com detecção do rosto no navegador (face-api.js) antes do envio.
- **Login em tempo real:** a imagem vai em Base64 para a API, que devolve nome, confiança e tempo de processamento.
- **Algoritmos HOG e CNN:** usa o modelo mais rápido e cai para o mais preciso quando necessário; tolerância ajustável por variável de ambiente.
- **Cache dos rostos em memória:** os encodings ficam carregados para não consultar o banco a cada login.
- **Integração com o cadastro de alunos** do sistema PHP já existente no projeto.
- **Health check** com o estado da API, do cache e do banco.

### Exemplo de resposta do login

```json
{
  "success": true,
  "name": "Aluno Exemplo",
  "confidence": 98.2,
  "processing_time": 0.45,
  "users_checked": 15
}
```

---

## 🏗️ Arquitetura

```mermaid
graph TD
    UI["🌐 Navegador<br/>webcam + face-api.js"] -->|"POST imagem Base64"| API["Flask API<br/>(Gunicorn)"]
    API <--> IA{"face_recognition / dlib<br/>HOG · CNN"}
    API <--> C["Cache de encodings<br/>em memória"]
    API <--> DB[("MySQL")]
    API -->|"GET alunos"| PHP["Sistema PHP<br/>do projeto"]
```

---

## 🧪 Qualidade e DevOps

- **Pytest:** testes das páginas, da comunicação com o banco (mock) e da integração com o PHP.
- **Flake8:** lint no pipeline.
- **GitHub Actions:** a cada push, instala as dependências de sistema do dlib, roda o lint e os testes.
- **Docker Compose:** sobe a API e o MySQL com um comando, já criando o banco.
- **Gunicorn** em produção, logs configuráveis e credenciais só em variáveis de ambiente.

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Back-end | Python 3.10 · Flask · Gunicorn |
| Visão computacional | face_recognition · dlib · OpenCV · face-api.js |
| Banco | MySQL 8 |
| Testes e CI | Pytest · Flake8 · GitHub Actions |
| Infra | Docker · Docker Compose |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>
