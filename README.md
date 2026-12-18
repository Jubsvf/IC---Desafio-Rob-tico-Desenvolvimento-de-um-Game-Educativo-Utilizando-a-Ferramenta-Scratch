# 🤖 Desafio Robótico: Desenvolvimento de um Game Educativo Utilizando a Ferramenta Scratch

[![Scratch](https://img.shields.io/badge/Plataforma-Scratch%203.0-FFAB19?style=for-the-badge&logo=scratch&logoColor=white)](https://scratch.mit.edu/projects/1271323448)
[![Evento](https://img.shields.io/badge/XX%20CICURV-UniRV%202026-2C0652?style=for-the-badge)](artigo/artigo_207_desafio_robotico.pdf)
[![Programa](https://img.shields.io/badge/Iniciação%20Científica-PIBIC%2FUniRV-4B0082?style=for-the-badge)](artigo/artigo_207_desafio_robotico.pdf)
[![Acesso Aberto](https://img.shields.io/badge/Código-Aberto%20(Scratch%20Cloud)-2EA44F?style=for-the-badge)](https://scratch.mit.edu/projects/1271323448)

Repositório oficial do projeto de Iniciação Científica (**PIBIC/UniRV**) apresentado no **XX Congresso de Iniciação Científica da Universidade de Rio Verde (XX CICURV)**, publicado nos *Anais do CICURV*, Rio Verde (GO), v. 20, 2026 (ISSN: 2179-0574).

> 🎮 **Jogue e inspecione o código em blocos diretamente no navegador:**
> **[https://scratch.mit.edu/projects/1271323448](https://scratch.mit.edu/projects/1271323448)**

---

## 📌 Sobre o Projeto

O **Desafio Robótico** é um Objeto de Aprendizagem Digital (OAD) desenvolvido na plataforma de programação visual **Scratch 3.0 (MIT)** e alinhado às diretrizes de **Computação na Educação Básica** da Base Nacional Comum Curricular (**BNCC**).

O projeto investiga como a lógica de programação visual em blocos, combinada a princípios de **Engenharia de Software**, **Jogos Sérios (*Serious Games*)** e ao **Construcionismo de Seymour Papert**, pode atuar como uma ponte lúdica e conceitual entre a modelagem algorítmica em software e a robótica física prática (como plataformas **Arduino** e **Lego**), eliminando barreiras sintáticas iniciais e reduzindo a evasão e a ansiedade no aprendizado.

### 🎯 Objetivos
- Projetar, desenvolver e validar a arquitetura de software e as diretrizes de experiência do usuário (**UX/UI**) do game educativo *Desafio Robótico*.
- Investigar como a articulação entre programação orientada a eventos, personagens afetivos e feedback visual imediato potencializa a compreensão da lógica computacional.
- Garantir modularidade, desacoplamento lógico e escalabilidade pedagógica para uso em escolas, oficinas de extensão universitária e capacitação docente na Educação Básica.

---

## 🏗️ Arquitetura de Software e Módulos Lógicos

A aplicação foi modelada sob o **paradigma de programação orientado a eventos**, com desacoplamento entre o motor lógico do jogo e os blocos de perguntas/desafios. As rotinas foram estruturadas em **cinco subsistemas complementares**:

1. **Captura de entradas** via comandos condicionais bidirecionais (`Se/Senão`) sincronizados com os eixos cartesianos $X$ e $Y$;
2. **Gerenciamento dinâmico de pontuação** e variáveis globais em memória;
3. **Laços de repetição contínua** (bloco `sempre`) orientados à metalinguagem computacional;
4. **Rotinas de sensoriamento virtual** e escuta de eventos do teclado para pré-calibração da robótica física;
5. **Máquina de transição de estados de cenário** via transmissão de *broadcast*.

### Correspondência Arquitetural com Conceitos de Robótica

| Módulo Lógico | Blocos no Scratch | Conceito Pedagógico e de Robótica |
| :--- | :--- | :--- |
| **Entrada e Decisão** | `pergunte e espere`, `Se/Senão` | Eixos cartesianos X/Y, cinemática e validação condicional |
| **Controle e Metalinguagem** | `sempre`, `mude [variável] para...` | Laços de iteração contínua e variáveis globais em memória |
| **Sensoriamento Virtual** | `tocando na cor...`, `tecla pressionada` | Tratamento de eventos assíncronos e pré-calibração para Arduino |
| **Gerenciamento de Estado** | `quando o cenário mudar para...`, `mostre/esconda` | Máquina de estados finitos e renderização condicional de atores |

---

## 🎨 Experiência do Usuário (UX/UI) e Design Afetivo

Com base em diretrizes de ergonomia afetiva e design cognitivo, o personagem principal (**Robô**) reage em tempo real às ações do estudante por meio de **três estados visuais**:

- 🤔 **`Robo_confuso`** — Estado de dúvida e escuta ativa durante a apresentação do desafio;
- 😄 **`Robo_feliz`** — Reforço positivo imediato diante de respostas corretas;
- 😢 **`Robo_triste`** — Reforço construtivo diante do erro, transformando-o em um momento formativo de depuração (*debugging*) sem interromper o fluxo da atividade.

Essa mecânica reduz a ansiedade diante do erro e estimula a persistência cognitiva e o protagonismo do estudante.

---

## 🚀 Como Executar e Inspecionar o Jogo

Não é necessário instalar nenhum software local nem possuir licenças:

1. Acesse o projeto publicado na nuvem oficial do Scratch:
   **[https://scratch.mit.edu/projects/1271323448](https://scratch.mit.edu/projects/1271323448)**
2. Clique na **bandeira verde** para iniciar a execução do jogo.
3. Para estudar, adaptar ou reutilizar os blocos lógicos, clique em **"Ver interior" (*See Inside*)** no próprio Scratch.

---

## 📂 Estrutura do Repositório

```text
.
├── artigo/
│   ├── artigo_207_desafio_robotico.pdf   # Artigo completo publicado nos Anais do XX CICURV (2026)
│   └── artigo_207_desafio_robotico.tex   # Código-fonte LaTeX do resumo expandido
└── README.md                             # Documentação do projeto
```

> **Nota sobre o arquivo `.tex`:** O arquivo LaTeX corresponde ao manuscrito submetido ao sistema editorial do XX CICURV e referencia os recursos visuais institucionais da editora da UniRV. Para leitura direta com todas as figuras e formatação oficial, utilize o arquivo [`artigo/artigo_207_desafio_robotico.pdf`](artigo/artigo_207_desafio_robotico.pdf).

---

## 🔭 Trabalhos Futuros

- Aplicação empírica do game em oficinas presenciais integradas a kits físicos de robótica educacional (como placas **Arduino**), com avaliação de ganho cognitivo pré e pós-teste.
- Expansão da plataforma para incluir módulos colaborativos e *multiplayer* voltados ao trabalho em equipe na Educação Básica.

---

## 👩‍💻 Autoria e Orientação

- **Júlia Faria Vieira** — Discente do Curso de Engenharia de Software (6º período), Universidade de Rio Verde (UniRV)  
  📧 `julia.vieira@academico.unirv.edu.br`
- **Daniela Cabral de Oliveira** — Docente Orientadora, Faculdade de Engenharia de Software, Universidade de Rio Verde (UniRV)  
  📧 `daniela.cabral@unirv.edu.br`

---

## 📖 Como Citar

```bibtex
@inproceedings{vieira2026desafio,
  title     = {Desafio Robótico: Desenvolvimento de um Game Educativo Utilizando a Ferramenta Scratch},
  author    = {Vieira, Júlia Faria and Oliveira, Daniela Cabral de},
  booktitle = {Anais do XX Congresso de Iniciação Científica da Universidade de Rio Verde (CICURV)},
  volume    = {20},
  year      = {2026},
  address   = {Rio Verde, GO},
  issn      = {2179-0574}
}
```

---

## 🙏 Agradecimentos

Este trabalho foi realizado com o apoio da **Universidade de Rio Verde (UniRV)**, por meio do **Programa Institucional de Bolsas de Iniciação Científica (PIBIC/UniRV)** e da **Pró-Reitoria de Pesquisa e Inovação**.
