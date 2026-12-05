# 📺 TV da Infância
 
Uma TV de tubo antiga que roda no navegador, feita para matar a saudade do tempo em que assistir TV não tinha preocupação nenhuma.
 
Gire o botão, ouça o chuvisco entre um canal e outro e deixe a programação rolar.
 
## O que ela tem
 
- **TV feita só de CSS:** moldura prateada, tela curva, linhas de varredura e brilho de vidro. Fica nítida em qualquer tamanho de tela, do celular ao monitor grande.
- **Botão de canal giratório** com chuvisco e ruído a cada troca.
- **12 canais programáveis.** Cada um pode tocar o que você quiser (veja abaixo).
- **Canais de exemplo** feitos do zero: barras de cor com bipe, desenho animado, jornal com letreiro rolando, vinheta de sessão de filmes e fim da programação.
- **Pular entre vídeos**, volume e atalhos de teclado.
- **Plano de fundo personalizável.**
- **Tudo fica salvo** no seu navegador.
 
## 🆕 Programe cada canal com o que você quiser
 
Clique em **Programar canais**, cole um link no canal que quiser e aperte Enter. A TV reconhece o tipo de link sozinha:
 
| Você cola | O que acontece |
| --- | --- |
| Playlist ou vídeo do **YouTube** | Toca dentro da TV e passa para o próximo vídeo sozinha. Vídeos indisponíveis são pulados. |
| Link do **Internet Archive** | Lê a lista de vídeos do item ou da coleção e toca um depois do outro. |
| Vídeo do **Vimeo** ou **Dailymotion** | Toca dentro da TV. |
| Arquivo de vídeo direto (`.mp4`, `.webm`, `.ogv`) | Toca e repete. |
| Qualquer outro site | A TV tenta abrir dentro da tela. Se o site bloquear, use o botão **Abrir no site ↗**. |
 
### 🎞️ Internet Archive: uma TV com programação de verdade
 
O [Internet Archive](https://archive.org) guarda muitos desenhos, comerciais e programas antigos, e permite que os vídeos sejam exibidos em outras páginas. Cole o endereço de uma coleção, por exemplo:
 
```
https://archive.org/details/classic_tv_1990s
```
 
Ao sintonizar o canal, a TV monta uma lista de até 200 vídeos em ordem aleatória, como uma programação de TV de verdade. Quando um vídeo termina, o próximo começa. Se algum não puder ser tocado pelo navegador, ele é pulado automaticamente.
 
### ⏭️ Pulando entre os vídeos
 
- Botões **⏮ Vídeo** e **Vídeo ⏭** na barra de controles.
- Teclado: `N` ou `PageDown` avança, `P` ou `PageUp` volta.
- Funciona em coleções do Internet Archive, playlists do YouTube e nos vídeos de **Meus vídeos**.
 
Troca de canal: botão giratório, números, botões da própria TV ou setas do teclado (← →).
 
## 🖼️ Plano de fundo
 
O botão **Plano de fundo** deixa você escolher o ambiente da sua TV:
 
- fundos prontos (madeira, azul, listrado e bolinhas);
- **enviar uma imagem** do seu aparelho;
- **colar o endereço (URL)** de uma imagem.
 
O botão **Restaurar** volta ao fundo original.
 
## 📁 Meus vídeos
 
O botão **Meus vídeos** carrega arquivos do seu computador ou celular, e cada um vira um canal extra. Nada é enviado para a internet.
 
## Rodando no seu computador
 
Não precisa instalar nada, é um único arquivo `index.html`.
 
O YouTube e o Internet Archive só funcionam em páginas com endereço web de verdade. Abrir o arquivo com duplo clique (`file://`) causa o **erro 153** do YouTube. Rode com um servidor local:
 
```bash
python3 -m http.server 8000
```
 
Depois abra `http://localhost:8000`.
 
## Publicando na internet
 
Funciona em qualquer hospedagem de site estático:
 
- **Vercel:** importe o repositório em vercel.com/new e clique em Deploy.
- **Netlify Drop:** arraste o `index.html` em app.netlify.com/drop.
- **GitHub Pages:** ative o Pages nas configurações do repositório.
 
O arquivo precisa se chamar `index.html` e ficar na raiz do projeto.
 
## Problemas comuns
 
| Problema | O que fazer |
| --- | --- |
| Erro 153 no YouTube | Abra por `https://` ou `http://localhost`, nunca direto pelo arquivo. |
| Vídeo do YouTube indisponível | O dono bloqueou a exibição fora do YouTube. Em playlists a TV pula para o próximo. |
| "Este conteúdo está bloqueado" | O site não permite aparecer dentro de outras páginas. Use o botão **Abrir no site ↗** ou procure o programa no Internet Archive. |
| "SEM SINAL" ou "INDISPONÍVEL" no Internet Archive | O item pode não ter vídeo em formato compatível com o navegador. Tente outra coleção. |
| Sem som no primeiro canal | O navegador só libera áudio depois do primeiro clique. Clique em Ligar. |
 
## Tecnologias
 
HTML, CSS e JavaScript puro, sem frameworks e sem dependências. A TV é desenhada em CSS, os efeitos visuais usam `canvas` e o som de chuvisco usa a Web Audio API.
 
## Aviso
 
Este projeto não hospeda nem distribui nenhum programa de TV. Os vídeos tocam pelos players de terceiros (YouTube, Vimeo, Dailymotion, Internet Archive) ou vêm dos arquivos do próprio usuário. Os direitos pertencem aos seus donos, e cada vídeo segue as regras do site de origem.
 
---
 
Feito com carinho e muita nostalgia. 
<img width="887" height="856" alt="image" src="https://github.com/user-attachments/assets/590365ae-22c3-493a-a0ef-e772b0fec6a8" />
