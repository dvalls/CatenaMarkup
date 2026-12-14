<p align="center">
  <img src="imagens/icone.png" width="96" alt="" />
</p>

<h1 align="center">Catena Markup</h1>

<p align="center">
  Capture um pedaço da tela, anote no editor do Catena e mande para a equipe.<br />
  Fica na bandeja do Windows e na barra de menus do Mac, a um atalho de distância.
</p>

<p align="center">
  <b>Versão 0.3.2</b> · 14 de dezembro de 2026
</p>

## Baixar

| Sistema | Instalador | Tamanho | Para quem |
| --- | --- | --- | --- |
| Windows | [**Catena.Markup_0.3.2_x64-setup.exe**](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.2/Catena.Markup_0.3.2_x64-setup.exe) | 3,2 MB | A maioria: instala só para o seu usuário |
| Windows | [**Catena.Markup_0.3.2_x64_pt-BR.msi**](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.2/Catena.Markup_0.3.2_x64_pt-BR.msi) | 4,9 MB | TI: instalação em várias máquinas (GPO, Intune) |
| Mac | [**Catena.Markup_0.3.2_universal.dmg**](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.2/Catena.Markup_0.3.2_universal.dmg) | 8,6 MB | Apple Silicon e Intel, macOS 12 ou mais novo |

Quem já tem o app instalado recebe as versões novas sozinho: ao abrir (e
depois uma vez por dia) o Catena Markup confere, baixa e se atualiza assim
que não houver captura nem janela aberta. A versão aparece no título das
janelas e no menu do ícone, que também tem "Verificar atualizações…" para
conferir na hora.

## Como funciona

1. Aperte **Ctrl+Shift+A** no Windows ou **⌘⇧A** no Mac (ou clique no ícone
   na bandeja e escolha *Capturar tela*).
2. Arraste sobre o que quer mostrar. Vale em qualquer monitor.
3. Copie, salve ou clique em **Anotar** para marcar o problema no editor do
   Catena e enviar para o projeto.

## Recursos

### Captura em todos os monitores

A tela congela no momento do atalho e você escolhe a área com calma. A medida
em pixels aparece enquanto arrasta; **Esc** ou o botão direito cancelam.

<img src="imagens/selecao.png" alt="Seleção de uma área da tela, com a medida em pixels" />

### Recorte pronto para usar

O recorte abre numa janela com o tamanho real da imagem. **Ctrl/⌘+C** copia
para colar no e-mail ou no chat, **Ctrl/⌘+S** salva em PNG e **Ctrl/⌘+E** leva
para o editor.

<img src="imagens/resultado.png" width="640" alt="Janela do recorte com Anotar, Salvar e Copiar" />

### Anotação no editor do Catena

Marque o que importa com as ferramentas de markup do Catena, no mesmo editor
que a equipe já usa no navegador. Ao enviar, a imagem vai para o projeto no
Catena e a biblioteca guarda o link de para onde foi. A anotação fica salva em
camadas: dá para reabrir e mudar depois.

<img src="imagens/anotacao.png" width="640" alt="Exemplo de planta anotada com nuvem de revisão, seta e textos" />

### Biblioteca de capturas

Toda captura fica guardada em `Imagens/Catena Markup`, com o aplicativo e a
janela de onde veio. Busque por nome, tag, aplicativo ou janela; filtre por
data ou pelas que já foram enviadas ao Catena; reabra no editor com as camadas
intactas. Duplique uma captura para anotar de outro jeito sem perder a
primeira. No editor, a faixa de recentes troca de imagem sem fechar a janela,
e o botão Nova captura fica sempre à mão. Também dá para colar uma imagem copiada de outro programa. O que vai
para a lixeira some de vez depois de 30 dias.

<img src="imagens/biblioteca.png" alt="Biblioteca com filtros, grade de capturas e detalhes da captura selecionada" />

<details>
<summary>No tema escuro</summary>

<img src="imagens/biblioteca-escura.png" alt="Biblioteca no tema escuro" />

</details>

### Sempre à mão

- Inicia com o sistema (dá para desligar no menu do ícone).
- Atualiza sozinho, com instaladores assinados para o atualizador.
- *Trocar escritório do Catena* no menu, para quem trabalha em mais de uma
  organização.

## Instalação

### Windows 10 e 11

- **`…_x64-setup.exe`**: instala só para o seu usuário, sem pedir
  administrador. É o indicado para a maioria.
- **`…_x64_pt-BR.msi`**: para a TI instalar em várias máquinas (GPO, Intune).

O instalador ainda não tem assinatura de código. Se o Windows mostrar "O
Windows protegeu o computador", clique em **Mais informações** e depois em
**Executar assim mesmo**.

### Mac (macOS 12 ou mais novo, Apple Silicon e Intel)

1. Abra o **`…_universal.dmg`** e arraste o Catena Markup para Aplicativos.
2. O app ainda não é assinado pela Apple. Na primeira vez, se o macOS disser
   que não pode abrir, vá em **Ajustes do Sistema › Privacidade e Segurança**
   e clique em **Abrir Mesmo Assim**.
3. Libere a **Gravação de Tela** quando o app pedir. Sem ela, a captura sai só
   com o papel de parede.

<img src="imagens/permissao-mac.png" width="380" alt="Aviso do app pedindo a permissão de Gravação de Tela no Mac" />

## Versões anteriores

- [**0.3.1**](https://github.com/dvalls/CatenaMarkup/releases/tag/v0.3.1) · 14 de dezembro de 2026 · [Windows .exe](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.1/Catena.Markup_0.3.1_x64-setup.exe) · [Windows .msi](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.1/Catena.Markup_0.3.1_x64_pt-BR.msi) · [Mac .dmg](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.1/Catena.Markup_0.3.1_universal.dmg)
- [**0.3.0**](https://github.com/dvalls/CatenaMarkup/releases/tag/v0.3.0) · 14 de dezembro de 2026 · [Windows .exe](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.0/Catena.Markup_0.3.0_x64-setup.exe) · [Windows .msi](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.0/Catena.Markup_0.3.0_x64_pt-BR.msi) · [Mac .dmg](https://github.com/dvalls/CatenaMarkup/releases/download/v0.3.0/Catena.Markup_0.3.0_universal.dmg)
- [**0.2.1**](https://github.com/dvalls/CatenaMarkup/releases/tag/v0.2.1) · 13 de dezembro de 2026 · [Windows .exe](https://github.com/dvalls/CatenaMarkup/releases/download/v0.2.1/Catena.Markup_0.2.1_x64-setup.exe) · [Windows .msi](https://github.com/dvalls/CatenaMarkup/releases/download/v0.2.1/Catena.Markup_0.2.1_x64_pt-BR.msi) · [Mac .dmg](https://github.com/dvalls/CatenaMarkup/releases/download/v0.2.1/Catena.Markup_0.2.1_universal.dmg)
- [**0.2.0**](https://github.com/dvalls/CatenaMarkup/releases/tag/v0.2.0) · 13 de dezembro de 2026 · [Windows .exe](https://github.com/dvalls/CatenaMarkup/releases/download/v0.2.0/Catena.Markup_0.2.0_x64-setup.exe) · [Windows .msi](https://github.com/dvalls/CatenaMarkup/releases/download/v0.2.0/Catena.Markup_0.2.0_x64_pt-BR.msi) · [Mac .dmg](https://github.com/dvalls/CatenaMarkup/releases/download/v0.2.0/Catena.Markup_0.2.0_universal.dmg)
- [**0.1.0**](https://github.com/dvalls/CatenaMarkup/releases/tag/v0.1.0) · 13 de dezembro de 2026 · [Windows .exe](https://github.com/dvalls/CatenaMarkup/releases/download/v0.1.0/Catena.Markup_0.1.0_x64-setup.exe) · [Windows .msi](https://github.com/dvalls/CatenaMarkup/releases/download/v0.1.0/Catena.Markup_0.1.0_x64_pt-BR.msi) · [Mac .dmg](https://github.com/dvalls/CatenaMarkup/releases/download/v0.1.0/Catena.Markup_0.1.0_universal.dmg)

---

<sub>As imagens desta página usam desenhos de exemplo. O Catena Markup faz
parte do <a href="https://catena.build">Catena</a>.</sub>
