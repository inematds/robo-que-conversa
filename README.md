# robo-que-conversa — qual kit comprar para ter um robô com IA que conversa com as pessoas

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Seu robô que conversa](guia/assets/banner.jpg)](https://inematds.github.io/robo-que-conversa/guia/)

## O que é

Este guia é uma **pesquisa de compra** para quem quer um robô que conversa com as pessoas usando inteligência artificial (IA). Ele compara 9 kits em três grupos: robôs de mesa que mexem a cabeça, placas com tela para montar um assistente de voz, e robôs com rodas, câmera, microfone e alto-falante. Para cada um você vê o preço em dólar, o que vem na caixa, se funciona sozinho e qual IA ele usa. Os dados são de 14/11/2026: **nada foi comprado nem testado ainda**, e os preços mudam. É só ler; quem quiser tem um pequeno programa que filtra os kits pelo que você precisa.

## 📖 Guia

Guia completo (grupos, tabelas, preços e qual comprar): **https://inematds.github.io/robo-que-conversa/guia/**

🎬 Vídeo: https://www.youtube.com/watch?v=hGNsx_B-JKA · Short: https://youtube.com/shorts/gg5jEXzIjes

## O que tem aqui

| Arquivo | Para quê |
|---|---|
| [FATOS.md](FATOS.md) | Cada número com fonte e data (fonte única do guia e do vídeo) |
| [dados/produtos.json](dados/produtos.json) | Os 9 kits: preço em US$, rodas, câmera, microfone, voz, tela, bateria, Wi-Fi, IA, link |
| [escolher.py](escolher.py) | Filtra os kits pelo que você precisa (só Python 3, sem instalar nada) |
| [test_escolher.py](test_escolher.py) | 8 testes do filtro |
| [guia/](guia/) | A página (PT, `en/`, `es/`) |

```bash
git clone https://github.com/inematds/robo-que-conversa.git
cd robo-que-conversa
python3 escolher.py --rodas --camera --ate 200   # PiCar-X e miniAuto Pro
python3 -m unittest test_escolher                # Ran 8 tests ... OK
```

## Quanto custa

O guia e o filtro de kits são grátis. O robô você compra: de cerca de US$ 19 a US$ 459,99 (14/11/2026), sem frete nem impostos. No PiCar-X com DeepSeek, a conversa é cobrada por uso, na sua conta. Nos outros kits, a IA online também pode ter custo: confira antes de comprar.

- **🧠 IA:** O guia não pede assinatura de IA. Ler a página e filtrar os kits não gasta o limite de nenhum plano.
- **⚙️ Programa, sem IA:** O filtro de kits roda no seu computador, só com Python 3. No PiCar-X, ouvir (Vosk) e falar (Piper) também usam programas locais, sem cobrança por uso.
- **🔌 Serviço externo:** DeepSeek (PiCar-X) cobra por uso. ChatGPT (TurboPi), modelo online (miniAuto Pro) e servidor XiaoZhi (placas e StackChan): custo não confirmado, confira antes.

## O que vem no kit

Este kit serve para você comparar 9 kits de robôs, peças e placas de voz com IA e chegar a uma lista curta do que cabe no seu bolso e no seu uso, antes de comprar. Para isso, você recebe:

**As peças principais**

- **[Filtro de kits](escolher.py)**: mostra, do mais barato ao mais caro, os kits com microfone e voz que atendem ao que você pediu, com preço, IA e link.
- **[Ficha dos 9 kits](dados/produtos.json)**: reúne preço aproximado em dólar, rodas, câmera, microfone, voz, tela, bateria, Wi-Fi, IA e link de cada kit.
- **[Caderno de fatos](FATOS.md)**: registra preços e fontes da pesquisa de 14/11/2026, o que não foi confirmado, os cuidados e a sugestão por uso.

**O que vem junto**

- **[Testes do filtro](test_escolher.py)**: confere em 8 testes se o filtro respeita rodas, câmera, orçamento e ordem de preço; não testa os robôs.

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Pesquisar os anúncios e as fichas dos fabricantes | links do pedido + sites oficiais | 🧠 sessão com o Nei |
| 2 | Gravar cada número com fonte e data | `FATOS.md` | 🧠 |
| 3 | Atualizar os dados dos kits | `dados/produtos.json` | 🧠 |
| 4 | Testar o filtro | `python3 -m unittest test_escolher` | ⚙️ |
| 5 | Capa e banners (Codex) | `gerar-capa.cjs` e `gerar-banner.sh` (skill projetos-landing-guia) | ⚙️ |
| 6 | Guia PT e traduções EN/ES | `guia/index.html`, `guia/en/`, `guia/es/` | 🧠 + ⚙️ `inema-traduz` |
| 7 | Revisor independente | Agent novo pelo runbook `revisor-independente.md` | 🤖 |
| 8 | Publicar | `git push` (GitHub Pages pelo Actions) | ⚙️ |
| 9 | Vídeo explicativo 16:9 e 9:16 no lives6 | `~/projetos/explicavideos/textos/robo-que-conversa/roda.sh` | 🤖 `claude -p` |
| 10 | Vídeo no guia, portal e Telegram INEMA.ROBOT | vigia `continua` (fase 2) | 🤖 |

---
INEMA.CLUB · https://inema.club
