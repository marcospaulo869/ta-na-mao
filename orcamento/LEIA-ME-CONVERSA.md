# App de Orçamento e Recibo: onde paramos

Este arquivo guarda o resumo da conversa com o Claude para retomarmos depois.
Para continuar, peça ao Claude: "leia a pasta orcamento do ta-na-mao e vamos retomar de onde paramos".

## Panorama (05/10/2026, noite)

### Onde o app está
- **Link próprio (o do celular):** https://marcospaulo869.github.io/ta-na-mao/orcamento/ . Aqui funcionam o "Segure e fale", a digital e o envio do PDF anexado. Os dados ficam só no aparelho em que foram feitos.
- **Link no Claude:** https://claude.ai/artifact/7yzK28BqRJmSpzt61nXdLG . Os dados ficam na sua conta do Claude (usado no notebook), mas ali o microfone e a digital são bloqueados.
- **Código:** `orcamento/index.html` no GitHub (`marcospaulo869/ta-na-mao`, branch `claude/project-thread-o7weyg`, PR #1 aberto e ainda não juntado na branch principal).

### O que já está pronto
1. **Entrada:** tela de boas-vindas com o selo da Madeira Forte e reflexo de luz; cadastro completo da empresa (CPF/CNPJ, IE, Instagram, endereço, logomarca, assinatura); senha com olhinho; entrar com a digital; apagar tudo e recomeçar.
2. **Orçamento:** botão "COMPRAR FORA" (06/10/2026): itens com letras e números em verde (o fundo fica igual ao resto da página, sem vermelho) e soma própria; os totais seguem a ordem do Marcos (06/10/2026): Materiais, Comprar fora, Total dos materiais (a soma dos dois), Mão de obra (igual ao Total dos materiais), Desconto e VALOR TOTAL, na tela e no PDF (a conta não mudou, só a ordem), onde os itens vão numa tabela separada igual à dos materiais, só com as letras em verde; os botões "+ Adicionar material", "COMPRAR FORA" e "Segure e dite" ficam presos logo acima da barra do Total enquanto a lista de materiais está na tela (06/10/2026; no celular ficam lado a lado numa linha); "+ Inserir item entre X e Y" virou um botão em destaque no meio da linha tracejada; cliente com endereço em campos e botões de copiar; validade em dias úteis; materiais com sugestões da aba Materiais; nome do material em MAIÚSCULAS com acentos automáticos; unidade (Un.) com lista para escolher num toque (UN, PAR, CX, CH, M, M², JG, KIT, PCT, RL, BR, TB, LT, GL, L, KG e "Outra" para digitar), sempre em MAIÚSCULAS, também na aba Materiais e no PDF (06/10/2026); ditado "Segure e fale"; inserir e reordenar itens; mão de obra automática igual ao valor total da compra dos materiais, incluindo os de Comprar fora (materiais × 1; regra do Marcos de 06/10/2026). Digitar outro valor deixa a mão de obra fixa, e o botão "Igualar ao valor dos materiais" (ou apagar o campo) volta ao automático; botões "Recibo" dentro do orçamento (06/10/2026): um no topo, ao lado das abas (no celular fica na linha do "Meus dados", porque ao lado das abas não cabe), e outro na barra de baixo, ao lado do "Enviar PDF" (no celular a barra fica em duas linhas: o Total em cima e Salvar, Recibo e Enviar PDF embaixo). Na aba Orçamento eles salvam o orçamento da tela e abrem o recibo dele, com o cliente e o valor que falta receber (o saldo, se já houver recibo de entrada); se um recibo de outro cliente estiver começado e não salvo, o primeiro toque só avisa; nas abas Salvos e Materiais só abrem o recibo; desconto em %; os campos Mão de obra e Desconto ficam lado a lado, do mesmo tamanho e alinhados, também no celular, com a explicação da mão de obra automática embaixo dos dois (06/10/2026); pré-contrato; assinatura do cliente.
2b. **Entrar (07/10/2026, pedido do Marcos no celular):** ao concluir o cadastro, ao entrar com a senha e ao trocar a senha, o app pede ao navegador para guardar a senha (no Chrome aparece "Salvar senha?"; o usuário é o e-mail do cadastro), e o login virou um formulário de verdade para o Chrome preencher sozinho. Logo depois de entrar com a senha, se o celular tiver leitor e a digital ainda não estiver ativada, aparece "Entrar com a digital?" com "Ativar a digital" e "Agora não" (pergunta uma vez por aparelho; dá para ativar depois em Meus dados). Dentro do Claude não aparece.
3. **Recibo:** valor por extenso; tipo (total, entrada, parcela, saldo); forma de pagamento; assinaturas; gerar a partir de um orçamento com o saldo que falta. Quando o recibo vem de um orçamento, o tipo ajusta o valor sozinho (pedido do Marcos, 06/10/2026): Pagamento total e Saldo final = o que falta receber; Entrada e Parcela = uma porcentagem do valor total do orçamento (botões 20%, 30%, 40%, 50% e "Outra" para digitar; começa em 50%), sem passar do que falta receber. O valor ainda pode ser digitado à mão. No PDF e na lista aparece "Entrada (50%)". O "Referente a" já vem pronto e se ajusta sozinho ao tipo, à porcentagem e aos valores, com o campo "Mão de obra de fabricação de" para completar (ex.: "Entrada de 50% (R$ 5.366,63) do valor total de R$ 10.733,26 do serviço de mão de obra de fabricação de móveis planejados da cozinha (orçamento nº 0001)."); o próximo recibo do mesmo orçamento já vem com esse campo preenchido; se o texto for mudado à mão, ele para de se ajustar até tocar em "Voltar ao texto automático"; no PDF a frase fica "referente à entrada..." / "referente ao saldo final..." (pedido do Marcos, 06/10/2026). No recibo há o par dos botões "Recibo" do orçamento: botões **Orçamento** no topo (ao lado das abas Recibo/Salvos; no celular na linha do "Meus dados") e na barra de baixo (Salvar, Orçamento, Enviar recibo), que abrem o orçamento de onde o recibo veio (sem orçamento ligado, ou na lista de recibos, abrem a aba Orçamento como estava; se houver um orçamento novo não salvo aberto, o primeiro toque só avisa). Do orçamento, "Recibo" volta ao mesmo recibo dele (começado ou já salvo); com o recibo salvo e saldo a receber aparece o botão "Fazer recibo do saldo (R$ ...)" para o próximo (pedido do Marcos, 06/10/2026: "transitar de um para o outro dentro do mesmo contexto").
4. **PDF:** cabeçalho com logomarca e dados; QR Code (WhatsApp, Instagram ou "Orçamento com valor estimado", que abre o link de autoatendimento colado em Meus dados) com o selo dourado no meio; estilo preto e dourado ou verde; assinaturas em azul BIC.
5. **Envio:** tela de compartilhar do celular com o PDF anexado (botão verde "Enviar o PDF"); no notebook, salva o PDF e abre a conversa no WhatsApp. Se o telefone do cliente (ou de quem pagou, no recibo) for igual ao seu de Meus dados, o app avisa embaixo do campo e, na hora de enviar, não mostra "Abrir WhatsApp de ..." (abriria a conversa com você mesmo; caso da Fabiana em 06/10/2026).
6. **Facilidades:** o que está na tela fica guardado ao atualizar a página, ao tocar em Sair ou se o app fechar, e a tela inicial mostra "Continuar" para o orçamento ou recibo que ficou pela metade (o cadastro também se guarda, menos a senha); item novo aparece no meio da tela; tocar num campo seleciona o que já está nele; listas de salvos; aba Materiais com os preços. **Pensado para o celular** (06/10/2026: 90% ou mais do uso é no celular): todos os botões têm área de toque de pelo menos 44 px (o tamanho da ponta do dedo); a barra de baixo mostra o Total, Salvar e Enviar PDF maiores numa linha só; as abas, o "‹ Início" e as setas ↑ ↓ e o × de cada item ficaram maiores; a etiqueta "COMPRAR FORA ✕" fica ao lado do número do item.

### Pré-contrato da Madeira Forte (06/10/2026)
- O pré-contrato do Marcos (20 itens, tirado do Orcamento_a-17.pdf) foi transcrito com acentos, pontuação e digitação corrigidos e virou o texto padrão quando a empresa é Madeira Forte (Meus dados e cada orçamento novo; orçamentos que ainda estavam com o texto genérico passam a mostrar o dele). Continua editável. Quem testa o app fica com o texto genérico.
- Os campos do pré-contrato têm a correção ortográfica do navegador e do teclado ligada.
- No PDF, texto longo sai com letra 9 e usa a página inteira; as assinaturas vão no fim.
- Cópia do texto: pre-contrato-madeira-forte.txt na pasta do projeto.

### Testes com outras pessoas (06/10/2026)
- Quem testa abre o link próprio no celular, instala na tela inicial e faz o cadastro com a própria empresa. Os dados ficam só no aparelho de cada um.
- A tela inicial tem o botão verde **Mandar sugestão**, que abre o WhatsApp do Marcos com uma mensagem pronta (diz se é celular ou computador e o tamanho da tela). Para o próprio Marcos o botão não aparece.
- O link do autoatendimento da Madeira Forte só vem preenchido no QR Code quando o nome da empresa é Madeira Forte; quem testa coloca o próprio link.

### O que falta para terminar a validação
- Em Meus dados, escolher no QR Code a opção "Orçamento com valor estimado" (criada em 06/10/2026). O link do autoatendimento, https://orcamento.madeiraforteplanejados.com.br, já vem preenchido e pode ser trocado. Antes de vender, tirar esse link padrão para cada comprador colocar o seu.
- Testar no celular: "Segure e fale", digital, botão "Enviar o PDF" e ler o QR Code com outro celular.
- No celular: colocar a logomarca, escolher preto e dourado e corrigir o campo IE (saiu o e-mail nele).
- Revisar o texto padrão do pré-contrato (forma de pagamento, prazo e garantia).
- Celular e notebook não se enxergam: escolher um aparelho principal ou fazermos a cópia de segurança (exportar e importar).
- Atualizar a cópia da pasta do PC (Documentos\ta-na-mao\orcamento), que está antiga.
- Juntar o PR #1 na branch principal quando você estiver satisfeito.

### O que falta para vender
- Contas no servidor: login de verdade, recuperar senha por e-mail e os mesmos dados no celular e no notebook (o backend do ta-na-mao já tem cadastro e planos).
- Cobrança dos planos (Stripe, que o ta-na-mao já usa).
- PDF gerado no servidor, com o selo travado de verdade.
- Termos de uso e política de privacidade (LGPD).
- Publicar na Play Store.
- Opcional: envio automático pelo WhatsApp (API oficial do WhatsApp Business, paga) e importar a lista de preços do fornecedor por planilha.

## O que você pediu (03/10/2026)

> Quero criar um app em que eu consiga gerar um orçamento de materiais, com quantidades e preços, e enviar para o cliente. Tem que ter data inicial e data de validade, tem que salvar em PDF, tem que ter assinatura no final e uma página "Obs" para já inserir o pré-contrato e enviar junto com o orçamento.

## O que decidimos

- O app é **separado**. Ele não mexe no app de medição do ta-na-mao, só fica guardado nesta pasta.
- Vamos ajustando ao longo da criação.

## O que já está pronto

- **App online:** https://claude.ai/artifact/7yzK28BqRJmSpzt61nXdLG
- **Código:** `orcamento/index.html`, um arquivo só. Ele também abre direto no navegador do computador (precisa de internet para carregar o gerador de PDF).
- **No GitHub:** repositório `marcospaulo869/ta-na-mao`, branch `claude/project-thread-o7weyg`.
- **Exemplo de PDF:** `exemplo-orcamento-0001.pdf`, nesta pasta.

### Telas
1. **Orçamento:** cliente (nome, CPF/CNPJ, telefone, e-mail, endereço da obra), data inicial, válido até, materiais (descrição, unidade, quantidade, preço unitário e total), mão de obra, desconto e total. Tem também o texto Obs/pré-contrato e a assinatura do cliente, que é opcional e feita no celular.
2. **Salvos:** lista dos orçamentos com selo de válido ou vencido. Dá para abrir, duplicar ou excluir.
3. **Meus dados:** nome ou empresa, CPF/CNPJ, telefone, e-mail, endereço, logo, sua assinatura (desenhada uma vez), validade padrão em dias, próximo número e texto padrão do pré-contrato.

### PDF
- **Página 1:** seus dados e logo, "ORÇAMENTO Nº 0001", cliente, data inicial, validade, tabela de materiais e totais.
- **Última página:** "Observações e pré-contrato", local e data, e as assinaturas do prestador e do cliente.
- No texto do pré-contrato, os campos {CLIENTE}, {TOTAL}, {VALIDADE} e {EMPRESA} são trocados automaticamente pelos dados do orçamento.

### Envio
O botão "Enviar PDF" salva o orçamento e leva o PDF ao WhatsApp (veja a atualização de 04/10).

## Atualização (03/10/2026, à tarde): cadastro e senha

Você disse que quer **vender o app depois**, então:
- **Primeiro acesso:** abre a tela de cadastro com seu nome, nome da empresa, CPF/CNPJ, inscrição estadual, profissão ou ramo, telefone/WhatsApp, e-mail, Instagram, CEP, rua e número, bairro, cidade, UF e logomarca. Nessa mesma tela você cria a senha (mínimo de 6 caracteres, digitada duas vezes).
- **Próximos acessos:** tela "Entrar" com a logomarca, o nome da empresa e o campo de senha. Tem também um botão "Sair" e, em Meus dados, a opção "Trocar senha".
- **QR Code:** aparece no topo do PDF, ao lado dos seus dados, e abre o seu WhatsApp ou o seu Instagram (você escolhe). Também dá para tirar.
- **Limite atual:** a senha protege o app neste navegador, mas ainda não é uma conta de verdade num servidor. Para vender, cada cliente precisa de uma conta própria, com recuperação de senha por e-mail e cobrança. O backend do ta-na-mao já tem cadastro com senha, planos e pagamento pelo Stripe, e pode servir de base para isso.
- Sua última mensagem terminou em "E logo abaixo...". Falta você dizer o que vai abaixo dos dados.

## Atualização (03/10/2026, noite): um app com duas funções

Decidimos fazer **um app só**, com Orçamento e Recibo juntos (mesmo cadastro, logomarca e senha; o recibo nasce do orçamento).
- **Tela inicial:** foto real de um profissional (imagens do próprio ta-na-mao, em `img/`), uma chamada que passa confiança e dois botões grandes, **Orçamento** (azul-petróleo, para passar confiança) e **Recibo** (laranja, para chamar a ação). Embaixo aparecem os números: orçamentos feitos, recebido no mês e quanto falta receber.
- **Recibo:** data, tipo (total, entrada, parcela ou saldo), quem pagou, valor com **valor por extenso** automático, forma de pagamento (Pix, dinheiro, cartão etc.), "referente a" e as assinaturas na tela de quem recebeu e de quem pagou. O PDF tem o texto "Recebi(emos) de..." e a quitação.
- **Gerar recibo** a partir de um orçamento salvo: preenche o cliente e o valor. Se já houver pagamentos, sugere o saldo e mostra no PDF o total, o que já foi recebido e o que falta.
- O cabeçalho do app mostra sua logomarca e o nome da empresa (ao tocar, volta para o início).

## Atualização (03/10/2026, noite): ditado por voz e inserir itens

- **Ditar item:** cada item da tabela tem o botão **Ditar** (microfone). Você fala, por exemplo, "MDF chapa branco TX 18 milímetros, quatro unidades, valor 289,90", e o app separa material, unidade, quantidade e preço sozinho. Também há o botão **Ditar novo item**, que cria a linha e já abre o ditado.
- Onde o navegador não deixa o app usar o microfone (como dentro da página do Claude), aparece uma caixa: você toca no microfone do teclado do celular, fala e toca em **Preencher**. O resultado é o mesmo.
- Palavras que o app entende como unidade: chapa, unidade/peça, metro, metro quadrado, par, caixa, rolo, barra, litro, quilo, pacote, jogo, kit, lata, galão, tubo. "Milímetros" e "centímetros" viram mm e cm na descrição. O valor pode ser dito como "valor 289,90", "R$ 42", "18 reais e 50 centavos" ou "valor R$ 225,00 a unidade" (veja a versão 64 mais abaixo).
- **Inserir entre itens:** entre duas linhas aparece "+ Inserir item entre 1 e 2". Cada item também tem as setas ↑ ↓ para mudar a ordem.

## Atualização (03/10/2026, noite): boas-vindas e recomeçar

- **Ordem das telas:** 1) **Boas-vindas** (foto da moça com o celular, chamada "Feche mais serviços com orçamentos que passam confiança", três vantagens, "Como funciona" em 3 passos e o botão laranja **Começar cadastro**); 2) **Cadastro** (dados, logomarca e senha, com "‹ Voltar"); 3) **Página inicial** com os botões Orçamento e Recibo. Nas próximas vezes, abre direto em **Entrar** (senha).
- **Recomeçar do zero:** em Meus dados, "Apagar tudo e recomeçar". Na tela Entrar, "Esqueci minha senha → Apagar tudo e cadastrar de novo". Os dois pedem dois toques. Serve para simular o primeiro acesso de um cliente que comprou o app.

## Decisão (03/10/2026, 22h): validar antes de vender

Marcos vai usar o app no dia a dia com os dados reais da empresa e a logomarca, para validar e anotar ajustes. Só depois de validado é que vamos montar a estrutura para vender (Play Store ou venda online), com contas no servidor, recuperação de senha e cobrança.

## Atualização (04/10/2026, manhã): Enviar PDF pelo WhatsApp e link próprio

- **Enviar PDF:** cada orçamento salvo tem o botão verde **Enviar PDF** (e cada recibo, **Enviar recibo**). O botão laranja da barra de baixo agora também se chama **Enviar PDF** / **Enviar recibo**.
  - No navegador do celular (Chrome), abre a tela de compartilhar já com o PDF anexado: escolha o WhatsApp e o contato.
  - Dentro do app do Claude (ou no computador), o app salva o PDF e mostra o botão **Abrir WhatsApp de (cliente)**, que abre a conversa com o número do cliente e a mensagem pronta. Lá você toca no clipe, em Documento, e escolhe o PDF.
- **Abas fixas:** as abas Orçamento / Salvos e Recibo / Salvos ficam presas no topo ao rolar a tela.
- **Link próprio (Chrome / Edge):** o app também pode abrir como site pelo GitHub Pages, em https://marcospaulo869.github.io/ta-na-mao/orcamento/ (depois de ativar em Configurações → Pages do repositório, branch `claude/project-thread-o7weyg`, pasta raiz). Ali o microfone do ditado e o compartilhar com o PDF anexado funcionam direto. No Chrome, "Adicionar à tela inicial" cria um ícone como se fosse um app. O ícone do app na tela do celular é o selo dourado da Madeira Forte em fundo branco (07/10/2026, pedido do Marcos; primeiro saiu em fundo preto e ele pediu branco com dourado; arquivos img/icone-selo-branco-*.png, com versão "maskable" para o ícone redondo do Android). Para trocar um ícone já instalado, é preciso remover o atalho e adicionar de novo. Na versão de venda, o ícone terá de ser outro (ou o de cada comprador).
  - Os dados do site ficam guardados no navegador do celular, separados dos dados do app no Claude. Por isso o cadastro é feito de novo lá. Limpar os dados do navegador apaga os orçamentos desse site.

## Atualização (04/10/2026, 9h30): botão Novo em destaque

- O botão **+ Novo orçamento** agora é grande, ocupa a largura toda e fica no topo da tela do orçamento e da lista de Salvos (azul-petróleo). No recibo, **+ Novo recibo** (laranja), também no topo do recibo e da lista.
- Se o orçamento ou recibo atual ainda não foi salvo, o primeiro toque avisa "Toque de novo: o atual não foi salvo", para não perder o que foi digitado.

## Atualização (04/10/2026, 11h40): selo no centro do QR Code e logomarca na cor das letras

Marcos pediu uma marca discreta (o app vai ser vendido), então a marca d'água grande no fundo das páginas foi tirada. No lugar, o selo Madeira Forte ficou dentro do QR Code (versão final na atualização das 12h30) e a logomarca do cliente pode sair em silhueta na cor das letras (opção "mono" em Meus dados).
- Corrigido: cidade repetida no cabeçalho do PDF quando "Rua e número" ficava em branco.

## Atualização (04/10/2026, 11h50): estilo preto e dourado

Marcos achou o azul-petróleo desalinhado com a página e com a logomarca dourada, e pediu uma versão em preto e dourado.
- Em **Meus dados → "Cores do app e do PDF"** há três estilos: **Preto e dourado** (logomarca nas cores originais), **Azul-petróleo com logomarca em silhueta** e **Azul-petróleo com logomarca original**. A troca aparece na hora; é guardada ao tocar em "Salvar meus dados".
- **Preto e dourado no PDF:** título e linhas em dourado escuro, cabeçalho da tabela preto com letras douradas, linhas e fundos num tom areia, textos em quase preto.
- **Preto e dourado no app:** papel claro quente com botões pretos e letras douradas; no modo escuro, fundo preto-quente com dourado vivo nos botões e destaques. O botão verde do WhatsApp continua verde.
- O azul-petróleo continua disponível, e é o padrão para quem comprar o app.

## Atualização (04/10/2026, 12h30): selo dourado fixo no QR e plano para a versão vendida

Marcos aprovou o estilo preto e dourado e decidiu:
- **Versão vendida:** o cabeçalho do PDF (nome da empresa, dados e logomarca) é todo editável por quem comprar, em Meus dados. Isso já funciona assim.
- **QR Code:** continua levando os dados de quem comprou (WhatsApp ou Instagram dele).
- **Selo da Madeira Forte fixo no QR:** dourado e quase transparente no centro, em todo PDF, sem opção para o cliente tirar. No PDF, o QR ficou um pouco maior (21 mm) e abre um espaço limpo no meio para o selo (opacidade 55%, 24% da largura do QR).
- Limite honesto: o selo está dentro do próprio arquivo do app. Quem tiver o arquivo pode editá-lo. Na versão de venda (loja de aplicativos ou servidor), o PDF e o selo devem ser gerados pelo servidor, aí o selo fica realmente travado.
- Teste com leitor automático: o QR continua lendo o WhatsApp. Falta o teste no celular de verdade (apontar a câmera para o PDF de exemplo).

## Atualização (04/10/2026, 15h30): maiúsculas automáticas

Pedido do Marcos: as palavras iniciais começarem com maiúscula nos campos do orçamento e do recibo, mesmo com o caps lock ligado, e correção de digitação.
- **Nomes (cliente e quem pagou) e endereço da obra:** cada palavra com inicial maiúscula, "da/de/do/dos/das/e" em minúscula (ex.: "JOÃO DA SILVA" vira "João da Silva"). No endereço a sigla do estado no fim fica em maiúsculas ("... - SP"). Nomes com maiúscula no meio ("McDonald", "iFood") não são mexidos.
- **Material e "Referente a":** só a primeira letra da frase em maiúscula. Se vier tudo em caps lock, o app passa para minúsculas e preserva siglas (MDF, MDP, PVC, LED, TX...). Medidas como "18MM" viram "18mm". No texto do recibo ("referente a ...") a primeira palavra volta para minúscula no meio da frase.
- **Quando corrige:** ao sair do campo e também ao salvar ou enviar. A correção não acontece enquanto digita, para não mexer no cursor (problema que já tivemos no celular).
- **Teclado do celular:** os campos pedem maiúscula automática ao teclado (nomes: cada palavra; textos: início da frase) e ligam a correção ortográfica do próprio celular.
- Limite: o app não tem dicionário próprio de português. A correção de erros de digitação é a do teclado do celular (ou o sublinhado do Chrome no notebook).

## Atualização (04/10/2026, 16h): campo de e-mail que cabe tudo

Pedido do Marcos: o campo de e-mail mostrar a informação inteira.
- O campo de **e-mail** (cliente no orçamento, quem pagou no recibo e Meus dados / cadastro) agora ocupa a **linha inteira**.
- Se o e-mail ainda for maior que o campo, a **letra diminui sozinha** até caber tudo (até 12 px no mínimo). Num celular de 360 px, um e-mail de uns 35 caracteres cabe com letra de uns 13 px. Acima de uns 45 caracteres no celular, o texto rola dentro do campo.
- Se quiser o mesmo ajuste em nome ou endereço, é só pedir.

## Atualização (04/10/2026, 16h30): endereço completo, botões de copiar e validade em dias úteis

Pedidos do Marcos: um endereço completo com botão de copiar (para nota fiscal ou pré-contrato) e as datas do orçamento novo se ajustando sozinhas.
- **Endereço da obra** agora tem campos separados: CEP, número, rua ou avenida, complemento, bairro, cidade e UF. Logo abaixo aparece o **Endereço completo** montado sozinho, por exemplo: "Rua das Flores, 120, Apto 32 - Centro, Passo de Torres - SC, CEP 88980-000". Isso também vai no PDF.
- O CEP ganha o traço sozinho ("88980000" vira "88980-000"), a UF fica em maiúsculas e rua, bairro e cidade recebem as maiúsculas automáticas.
- Botões: **Copiar endereço** (só a linha do endereço) e **Copiar dados do cliente** (nome, CPF/CNPJ, telefone, e-mail e endereço, um por linha). Em Meus dados: **Copiar dados da empresa**.
- Se o navegador não deixar copiar, o texto fica selecionado na tela para copiar pelo menu.
- Orçamentos antigos: o endereço que estava em um campo só vai para "Rua ou avenida", nada se perde.
- Pré-contrato: além de {CLIENTE}, {TOTAL}, {VALIDADE} e {EMPRESA}, agora aceita **{DOCUMENTO}** (CPF/CNPJ do cliente) e **{ENDERECO}** (endereço completo). O texto padrão para cadastros novos já usa os dois no item 1. O texto que você já salvou em Meus dados não foi alterado; se quiser, coloque {DOCUMENTO} e {ENDERECO} nele.
- **Datas automáticas:** todo orçamento novo abre com a data de hoje e validade de **10 dias úteis** (segunda a sexta, sem contar feriados nacionais e a Sexta-feira Santa). Feriados da cidade ou do estado não entram na conta. Se trocar a data inicial, a validade anda junto. Em Meus dados → Preferências, o campo agora é "Validade padrão (dias úteis)"; quem tinha 15 (o padrão antigo) passou para 10.

## Atualização (04/10/2026, 17h): memória de materiais e aba Materiais

Pedidos do Marcos: (1) ao digitar um material (ex.: "chapa MDF branco"), abrir sozinha uma janela com o que já foi usado e, com um toque, preencher tudo; (2) um "banco de dados" separado, ao lado de Orçamento e Salvos, para atualizar nomes e preços (MDFs que saem de linha, preços que mudam na planilha do fornecedor).
- **Sugestões ao digitar:** no campo Material, a partir de 2 letras aparece a janela "Da sua memória" com até 6 materiais. Pode digitar só o começo das palavras, em qualquer ordem e sem acento ("mdf br" acha "Chapa MDF branco TX 18 mm"). Um toque preenche material, unidade e preço e o cursor vai para a quantidade. No notebook também dá para usar as setas e o Enter (Tab fecha a janela e vai para Un.). A janela fica logo abaixo do campo e empurra Un./Qtd./Preço para baixo, sem cobrir nada. Se o material não tiver preço na lista, o preço fica vazio e o cursor vai para ele.
- **Aba Materiais** (Orçamento | Salvos | Materiais): a lista completa em ordem alfabética, com busca. Dá para mudar nome, unidade e preço de cada material, criar um material novo ("+ Novo material") e apagar (dois toques). Mostra em quantos orçamentos cada um foi usado e a data do último uso.
- **Como a lista se enche:** ao salvar um orçamento, os materiais novos entram na lista. A lista manda: salvar um orçamento não muda nome nem preço de um material que já está nela (só completa unidade ou preço se estiverem vazios). Preço novo, você muda na aba Materiais. Orçamentos já salvos não mudam.
- Materiais apagados ou renomeados na lista não voltam sozinhos quando você salva de novo um orçamento antigo ou faz uma cópia dele.
- Na primeira vez que o app abre com essa versão, a lista é montada com os materiais dos orçamentos que você já tinha salvo.
- "18mm" e "18 mm", "2,75x1,85" e "2,75 x 1,85", "m2" e "m²" contam como o mesmo material (não criam repetidos). Preços da lista ficam sempre em centavos (1,255 vira 1,26). A lista guarda até 500 materiais; passou disso, saem os que estão há mais tempo sem uso.
- A lista fica na sua conta: é a mesma no celular e no notebook. O app busca a versão mais nova ao abrir um orçamento, ao tocar no campo Material e ao abrir a aba Materiais. Se a internet falhar, nenhuma mudança grava por cima da lista guardada: ela fica esperando e é guardada na próxima vez. "Apagar tudo e recomeçar" também apaga a lista.
- Antes de publicar, a versão passou por uma revisão com cinco revisores (celular, dados entre aparelhos, aba Materiais, integração e busca); os problemas encontrados foram corrigidos e conferidos com os próprios testes deles.

## Atualização (04/10/2026, 17h30): Orçamento e Recibo abrem na lista

Pedido do Marcos: ao tocar em Orçamento na tela inicial, ver o botão "+ Novo orçamento" e, logo abaixo, todos os orçamentos já salvos, em vez de cair direto no formulário.
- **Orçamento** (tela inicial) abre a aba Salvos: "+ Novo orçamento" em cima e a lista "Orçamentos salvos (N)" embaixo, do mais novo para o mais antigo. "Abrir" leva ao formulário daquele orçamento.
- **Recibo** ficou igual: "+ Novo recibo" em cima e "Recibos salvos" embaixo.
- A aba "Orçamento" lá em cima continua levando ao formulário (por exemplo, para voltar a um orçamento que ainda não foi salvo).

## Atualização (04/10/2026, 21h): microfone como no WhatsApp

Marcos disse que o botão "Ditar" não ouvia nada (nem com um toque, nem segurando) e pediu o jeito do WhatsApp.
- **Segure e fale**: segure o botão do microfone enquanto fala; ao soltar, o item é preenchido (material, unidade, quantidade, valor). Arrastar o dedo para longe do botão cancela. Toque rápido mostra o aviso "Segure o botão enquanto fala".
- **Por que não ouvia**: dentro do link do Claude a página não recebe permissão para usar o microfone (não existe essa permissão para apps publicados lá). O app agora detecta isso: o botão vira "Ditar", um toque abre o campo já com o teclado e a mensagem "O microfone do app está bloqueado aqui. Toque no 🎤 do teclado e fale. Depois toque em Preencher." No notebook com Windows a dica é "Windows + H".
- O "segurar e falar" de verdade funciona onde o navegador libera o microfone: o app aberto como site próprio ou a futura versão da Play Store.

## Atualização (04/10/2026, 23h): ditado dentro do Claude

- No notebook (app do Claude), o app mostrou "Ditar" e a caixa com "Windows + H": a página não recebe o microfone ali. Dentro do Claude, o jeito que funciona é o microfone do teclado (celular: 🎤 do teclado; notebook: Windows + H) e depois "Preencher".
- A caixa agora mostra, em letra pequena, o motivo do bloqueio ("Motivo: ...").
- Corrigido: o total do item saía do painel na tela larga (versão 20); o toque no Ditar às vezes caía em outro botão logo depois de a caixa abrir (versão 21).
- Em aberto: escolher entre ficar no Claude (recomendado enquanto valida) ou abrir um link próprio (GitHub Pages), onde o "Segure e fale" funciona no Chrome, mas os dados ficam só no aparelho.

## Atualização (05/10/2026): link próprio no celular e ajustes do dia

- **Link próprio ligado** (GitHub Pages). Cada vez que o app muda, ele se atualiza sozinho em cerca de 1 minuto.
- **Tela inicial:** selo da Madeira Forte acima do título, com um reflexo de luz passando (testamos no canto e voltamos para cima).
- **Material em MAIÚSCULAS** com acentos e erros comuns corrigidos ao sair do campo ("dobradica" vira DOBRADIÇA).
- **Rascunho:** atualizar a página não apaga mais os itens; o app volta na mesma tela.
- **Digital** para entrar (ativa em Meus dados) e **olhinho** para ver a senha. A senha continua valendo.
- **Tocar num campo** seleciona o que já está nele; tocar de novo põe o cursor no lugar.
- **Desconto em %** sobre materiais + mão de obra.
- **Assinaturas em azul BIC**, inclusive as antigas.
- **Envio do PDF:** o WhatsApp não deixa site nenhum anexar arquivo direto na conversa; o PDF só vai pela tela de compartilhar do celular. Quando ela não abre sozinha, aparece o botão verde "Enviar o PDF".

## Atualização (07/10/2026, madrugada): dados sumiram no celular e cópia de segurança

- **O que houve:** Marcos abriu o app pelo ícone no celular depois da versão de "Salvar senha" e o cadastro tinha sumido. O código não apaga nada ao atualizar (só "Apagar tudo", com dois toques); testamos atualizar no meio e depois do cadastro, e também abrir com a versão anterior. O mais provável é que os dados tenham ficado em outro navegador ou que o celular tenha limpado os dados do site. O banco do app no Claude continua com os testes de 03 a 05/10, intactos. O orçamento da Fabiana está no notebook.
- **Cópia de segurança** (Meus dados → "Cópia de segurança"): "Fazer cópia agora" cria um arquivo `copia-de-seguranca-orcamento-AAAA-MM-DD.txt` com o cadastro (com a senha protegida), os orçamentos, os recibos, a lista de materiais e o que está aberto na tela. No celular abre o compartilhar (WhatsApp, e-mail, Drive); no computador baixa o arquivo. O arquivo é .txt porque o compartilhar do Android não aceita .json.
- **Restaurar:** "Restaurar uma cópia" (Meus dados) ou "Já tenho uma cópia de segurança" (boas-vindas e cadastro). Num aparelho sem cadastro, tudo volta e você entra com a senha que usava. Num aparelho com cadastro, os orçamentos e recibos se juntam (vale a versão mais nova de cada um), os dados da empresa passam a ser os da cópia e a senha do aparelho continua. Serve também para passar tudo do notebook para o celular.
- **Lembrete no Início:** "Faça uma cópia de segurança" aparece quando há orçamento ou recibo salvo e nunca houve cópia, ou quando já passaram 3 dias e algo mudou depois da última.
- O app também pede ao navegador para não apagar os dados do site sozinho (no Chrome não aparece pergunta).

## Atualização (07/10/2026, madrugada): importar orçamentos do app antigo

- Marcos manda o PDF de um orçamento do app antigo (o primeiro foi o Orcamento_a-22.pdf, da Sandra) e o Claude transcreve: cliente, cidade, datas, itens, quantidades, preços e observações.
- As transcrições ficam em `/mnt/project-files/orcamento/importar/antigos.json`. O `gerar.py` da mesma pasta monta o arquivo `importar-orcamentos-AAAA-MM-DD.txt`, sempre com todos os orçamentos já transcritos.
- **No app:** botão **Importar orçamentos** no Início (cartão "Tem orçamentos de outro app?") e em Orçamento → Salvos, logo abaixo do "+ Novo orçamento" (também serve o "Restaurar uma cópia" de Meus dados). O fim do Início mostra a versão do app ("Versão N"), para conferir se o celular já abriu a versão nova. Aparece "Importar 1 orçamento?" com a lista, e eles entram nos Salvos.
- **Nada é apagado:** o cadastro, a numeração e a lista de materiais não mudam. Importar o mesmo arquivo de novo não duplica, e se você mudou um importado, fica a sua versão.
- O importado guarda o código do app antigo ("a-22") no lugar do número: aparece assim na lista, no título, no PDF e no recibo, e fica depois dos orçamentos do app na lista.
- O preço do PDF antigo já é o do móvel pronto, por isso a mão de obra vem zerada e digitada (não automática) e o total fica igual ao do PDF.

## Atualização (07/10/2026, madrugada): botão "Ver PDF" (versão 59)

- **Para que serve:** ver a folha do orçamento exatamente como o cliente vai receber, antes de enviar. Não salva, não envia, não baixa e não gasta número.
- **Onde fica:** em Orçamento → Salvos, cada cartão tem **Ver PDF** ao lado do Excluir. Na tela do orçamento, **Ver PDF** fica na barra de baixo, ao lado do Total (antes de Salvar e Enviar PDF); ali ele mostra o que está na tela agora, mesmo sem salvar, já com o número que o orçamento vai ganhar.
- **Na folha:** dá para rolar por todas as páginas (orçamento e pré-contrato). Tocar na folha aumenta e tocar de novo volta. "Fechar" ou o botão voltar do celular fecham a folha. "Enviar PDF" fecha a folha e faz o mesmo que o botão Enviar PDF (na tela do orçamento, salva e envia).
- **Sem internet:** a folha é desenhada pelo pdf.js (carrega na primeira vez). Se ele não carregar, aparece "Baixar o PDF".

## Atualização (08/10/2026): Un. menor e caixinha para conferir a soma (versões 60 e 61)

- **Campo Un. menor:** no notebook o Un. tem largura fixa pequena e o espaço foi para Qtd. e Preço. No celular também ficou mais estreito.
- **Caixinha em cada item:** fica ao lado do total do item (no notebook, à direita do ×; no celular, embaixo do ×). No topo da lista, **Todos** seleciona ou limpa todos de uma vez (fica meio marcado quando só alguns estão).
- **Para que serve (Marcos, 08/10):** conferir a soma antes de gerar o PDF, item por item, para achar erro de soma. O item selecionado fica apagado, com o total riscado e a etiqueta "SELECIONADO", e aparece o quadro **Conferência** acima dos totais: "Selecionados (N itens)", "Materiais sem os selecionados" e, se houver, "Comprar fora sem os selecionados".
- **Não muda o orçamento:** os totais de baixo, a barra, o PDF, os Salvos e o recibo continuam com todos os itens. A seleção não é salva; some ao reabrir o orçamento ou recarregar a página. Ver PDF e Enviar PDF avisam quando há itens selecionados ("O PDF sai com todos os itens").
- A versão 60 tirava os selecionados da conta e do PDF; a 61 corrigiu para só conferir, depois que o Marcos explicou o uso.

## Atualização (09/10/2026): o app lê o PDF do app antigo (versão 62)

- **O problema:** no celular, em "Importar orçamentos", o PDF do app antigo aparecia apagado e não dava para tocar. O botão só aceitava o arquivo de importação (.txt) que o Claude montava.
- **Agora:** "Importar orçamentos" (Início e Salvos) aceita o próprio PDF do app antigo (Orcamento_a-NN.pdf), e dá para escolher vários de uma vez. O app lê o PDF (com o mesmo leitor do Ver PDF, precisa de internet) e mostra "Importar N orçamentos?" com número, cliente e total.
- **O que ele lê:** cliente, contato, endereço (cidade e UF, ou rua quando tem número), número do orçamento, criado em, válido até, os itens (descrição, quantidade e preço; descrição em duas linhas vira uma só), o total e as observações. A descrição do projeto que fica embaixo do cliente vai para o início do Obs como "PROJETO: ...". Igual à transcrição manual do a-22.
- **Conferência:** se a soma dos itens não bater com o total do PDF, a pergunta mostra um aviso "Atenção" para conferir depois. PDF que não é do app antigo aparece como "não deu para ler".
- O arquivo .txt de importação continua funcionando. Importar o mesmo PDF de novo não duplica.

## Atualização (10/10/2026): Total da barra muda ao marcar itens (versão 63)

- **Pedido do Marcos:** com a lista comprida no celular, ele marca e desmarca itens e precisa ver a diferença no Total de baixo, sem rolar até os totais.
- **Agora:** com algum item marcado, o Total da barra de baixo passa a ser a conta sem os marcados (mão de obra automática e desconto refeitos), em destaque, e em cima aparece "Sem marcados: −R$ X" com quanto saiu. Desmarcou tudo, volta a "Total" com todos os itens.
- O quadro Conferência ganhou "Mão de obra sem os marcados" (quando a mão de obra é automática) e "Total sem os marcados".
- Os textos agora falam em **marcar**, como o Marcos chama: etiqueta "MARCADO", "Marcados (N itens)", "Materiais sem os marcados".
- Continua só na tela: o quadro de totais, o PDF, os Salvos, o recibo e o orçamento salvo seguem com todos os itens.

## Atualização (10/10/2026): ditado pega o valor no fim da frase (versão 64)

- **Pedido do Marcos:** ditando "chapa de MDF branco TX Ultra, 6 milímetros, 4 unidades, valor R$ 225,00 a unidade", o app preenchia material, unidade e quantidade, mas não o valor.
- **Causa provável:** o leitor da frase já entendia esse texto. O que se perdia era o fim da fala: ao soltar o botão, o app esperava só 2,5 s pelo celular terminar de entender, e o valor é a última coisa falada.
- **Agora, ao soltar o botão:** o app ainda ouve mais um instante (a última palavra não é cortada) e espera até 6 s o celular entregar o fim da frase. O botão mostra "Aguarde…" e a caixa diz "Terminando de entender o que você falou…".
- **Se mesmo assim faltar o valor (ou a quantidade):** a caixa do ditado fica aberta, mostra "O celular ouviu: ..." com a frase inteira e diz o que faltou. Basta segurar o microfone do item e falar só o que faltou ("valor 225", "225" ou "4 unidades"); o resto do item fica como estava (a unidade CH não vira UN). Ou digitar no campo.
- **O leitor da frase entende mais jeitos de falar o valor:** "a unidade", "cada", "cada uma", "por unidade", "o metro", "o par"; "no valor de", "com o valor de", "valor é"; "R$ 225.00" e "225 00"; valor por extenso ("duzentos e vinte e cinco reais", "mil e duzentos"); e o número solto logo depois da quantidade no fim ("4 chapas 225").
- **Descrição mais limpa:** "chapa de MDF branco" vira "MDF BRANCO" com unidade CH (antes ficava "DE MDF BRANCO"), e medidas com vírgula como "2,75 x 1,84" não ganham mais espaço depois da vírgula.

## Atualização (10/10/2026): botão voltar do celular volta uma tela (versão 65)

- **Pedido do Marcos:** a flechinha de voltar do celular (a do quadradinho e da bolinha) fechava o app, até com o Ver PDF aberto. Ele queria que ela fizesse o mesmo que o Fechar: voltar para a tela anterior.
- **Agora cada tela aberta por um toque vira um passo do voltar.** Por exemplo: Início, Orçamento (Salvos), aba Orçamento, Ver PDF. A flechinha fecha o PDF, depois volta para os Salvos, depois para o Início. No Início ela sai do app, como em qualquer app do Android.
- **O que está por cima da tela fecha primeiro:** a folha do Ver PDF, a janela de enviar pelo WhatsApp e a pergunta de importar ou restaurar. Voltar fecha só elas e a tela continua onde estava.
- **Botão Início (em cima) e "‹ Início":** levam ao Início e zeram os passos. Depois disso, a flechinha sai do app.
- **Abrir um orçamento dos Salvos** e depois voltar leva de volta aos Salvos. O mesmo vale entre Orçamento e Recibo.
- Recarregar a página no meio mantém a tela e os passos. Depois de "Sair", a flechinha não abre o app sem a senha.

## Atualização (02/11/2026): assinatura funciona com o touchpad do notebook (versão 66)

- **Pedido do Marcos:** em Meus dados, o campo "Sua assinatura" não ativava para assinar (notebook, tema preto e dourado).
- **O que vi:** o campo só riscava enquanto o botão do mouse estava apertado. Com o touchpad, que quase sempre é só tocado e arrastado sem segurar o clique, nada aparecia. Com o mouse apertado e no celular com o dedo, funcionava.
- **Agora, no notebook:** um clique no quadro liga a caneta. A borda fica dourada e aparece "Caneta ligada: mova para assinar. Clique de novo para soltar." O traço segue o ponteiro sem precisar segurar. Para soltar: clicar de novo, sair do quadro com o ponteiro ou apertar Esc. Clicar e arrastar com o botão apertado continua funcionando como antes.
- Um toque sem arrastar deixa um ponto, para mostrar que o campo está ativo. No celular, com o dedo, continua igual.
- Vale para todos os quadros de assinatura: Meus dados, cliente no orçamento e as duas do recibo.
- Lembrete: depois de assinar em Meus dados, toque em **Salvar meus dados** para a assinatura ir para os PDFs.

## Atualização (02/11/2026): assinar com o touchpad ficou fácil (versão 67)

- **Retorno do Marcos:** ele quer assinar com o touchpad do notebook. O print mostrava só um tracinho no canto do quadro.
- **O que atrapalhava na versão 66:** a caneta desligava ao sair do quadro, e o "tocar e arrastar" do touchpad desligava a caneta em vez de riscar.
- **Agora:**
  - Um toque abaixa a caneta: a borda fica dourada e aparece "Caneta abaixada: deslize para escrever. Toque de novo para levantar".
  - Com a caneta abaixada, deslizar o dedo escreve, e o "tocar e arrastar" também escreve. Só um toque sem arrastar levanta.
  - Saindo do quadro com a caneta abaixada, o traço só para, sem ligar a saída à volta. Clicar fora do quadro (em Salvar, por exemplo) ou apertar Esc levanta a caneta.
- **Dica fixa no notebook,** embaixo de cada quadro: "No touchpad: toque uma vez para baixar a caneta, deslize o dedo para escrever e toque de novo para levantar. Faça isso em cada parte da assinatura." No celular a dica não aparece.
- **Botão Desfazer** ao lado do Limpar: volta o último traço (de abaixar a levantar a caneta). Também desfaz o Limpar.
- **Traço mais suave:** o app liga os pontos com curvas, e o traço do touchpad não fica serrilhado.
- **No PDF:** a assinatura é recortada e centralizada no espaço da assinatura. Uma assinatura pequena (feita num canto, comum no touchpad) é ampliada até 2,5 vezes.
- Vale para todos os quadros: Meus dados, cliente no orçamento e as duas do recibo. Depois de assinar em Meus dados, toque em **Salvar meus dados**.

## Atualização (02/11/2026): assinatura por foto do papel (versão 68)

- **Retorno do Marcos:** a assinatura feita no touchpad ficou feia. Ele quer assinar num papel, tirar uma foto "como um scanner" e usar no app.
- **Em Meus dados → Sua assinatura,** há o botão **Usar foto da assinatura**:
  - No celular ele abre a câmera ou a galeria. No notebook, escolha o arquivo da foto (por exemplo, mande a foto para você mesmo pelo WhatsApp Web e baixe).
  - O app tira o fundo: papel, sombra, luz desigual, a mesa em volta da folha e a poeira. Fica só a tinta, em azul, com fundo transparente e recortada.
  - Pingo de i e acento perto da assinatura ficam. Pontinhos de sujeira, que são menores que o traço da caneta, saem.
  - A assinatura aparece no quadro. Confira e toque em **Salvar meus dados**. O Desfazer volta para a assinatura de antes.
  - Se a foto não tiver assinatura (ou estiver muito escura), aparece: "Não achei a assinatura na foto. Tire de perto, em papel branco, com boa luz e caneta escura."
- **Dica para a foto:** folha branca sem linhas, caneta azul ou preta, foto de perto, com boa luz e sem flash.
- **No PDF:** a assinatura guardada agora é só o traço, recortado justo. O PDF a encaixa no espaço da assinatura sem esticar nem achatar, centralizada e apoiada na linha. Isso vale também para as assinaturas feitas no quadro.
- **Recibo:** um recibo novo, ainda não salvo, passa a usar a assinatura nova assim que você salva Meus dados.

## Atualização (02/11/2026): PDF sem página quase vazia (versão 69)

- **Retorno do Marcos:** o PDF criou uma página desnecessária entre os totais e o pré-contrato, só com o cabeçalho e a linha "Orçamento válido até...".
- **Causa:** quando os totais terminavam perto do fim da folha, essa linha pulava sozinha para uma página nova, e o pré-contrato começava em outra.
- **Agora:** a linha fica embaixo do VALOR TOTAL sempre que cabe antes do rodapé. Se não couber, ela vai para o alto da página do pré-contrato ("Orçamento válido até ... Condições e assinaturas abaixo."). Nunca há uma página só para ela.
- Conferido com 204 orçamentos de tamanhos diferentes (com e sem Comprar fora, com e sem desconto).

## Atualização (02/11/2026): enviar o PDF junto com a mensagem (versão 70)

- **Pergunta do Marcos:** ao enviar pelo WhatsApp vai só a mensagem ou o PDF também? Ele quer que abra a conversa do cliente com a mensagem e o PDF anexado.
- **O que o WhatsApp permite:** um site não consegue abrir a conversa de um contato já com um arquivo anexado. O link do WhatsApp (wa.me) abre a conversa certa, mas só com o texto. O arquivo só vai junto pela tela de compartilhar do aparelho, e aí a pessoa escolhe o WhatsApp e o contato.
- **No celular (como já era):** Enviar PDF abre a tela de compartilhar com o PDF e a mensagem. Escolha o WhatsApp e a conversa do cliente: vai o PDF com a mensagem.
- **No notebook (novo):**
  - Se o Chrome deixa (Windows), a janela de envio tem o botão **Enviar o PDF**, que abre a janela Compartilhar do Windows com o PDF e a mensagem. Nela, escolha o WhatsApp e a conversa do cliente.
  - O PDF também é salvo no computador (normalmente na pasta Downloads). Se o WhatsApp não aparecer na janela do Windows, use **Abrir WhatsApp de (cliente)**: abre a conversa com a mensagem, e o PDF é anexado pelo clipe → Documento → pasta Downloads, ou arrastando o PDF da lista de downloads do Chrome para a conversa.
  - Os textos da janela agora dizem "PDF salvo no computador" (antes dizia "no celular" também no notebook) e explicam que o link leva só a mensagem.
- Vale também para o envio do recibo.

## Atualização (02/11/2026): mensagem do WhatsApp editável (versão 71)

- **Pedido do Marcos:** deixar o campo da mensagem editável na janela "Enviar pelo WhatsApp". O print dele mostrou que o botão **Enviar o PDF** (janela Compartilhar do Windows) já aparece no notebook dele.
- **Agora:** a mensagem fica num campo com o título "Mensagem (pode mudar antes de enviar)". Dá para apagar, acrescentar ou trocar o texto, e o campo cresce junto.
- O texto mudado é o que vai em **Enviar o PDF**, **Abrir WhatsApp de (cliente)**, **Escolher outro contato** e **Copiar mensagem**.
- A mudança vale só para esse envio. O próximo envio começa de novo com a mensagem pronta.
- **No celular,** quando a tela de compartilhar abre direto, a mensagem pode ser mudada no próprio WhatsApp antes de enviar (ela aparece junto do PDF).

## Atualização (02/11/2026): botão Salvar mensagem (versão 72)

Marcos pediu um botão de salvar na janela "Enviar pelo WhatsApp", para confirmar que a mensagem editada é a que vai.
- Ao lado de "Fechar" agora tem "Salvar mensagem". Quando a mensagem é mudada, o botão fica destacado e aparece "Você mudou a mensagem. Toque em Salvar mensagem para guardar."
- Ao tocar em Salvar: "✓ Mensagem salva. É ela que vai no Enviar o PDF, no Abrir WhatsApp e no Copiar mensagem." e o botão vira "Mensagem salva ✓".
- A mensagem salva fica guardada no orçamento (ou no recibo). Da próxima vez que ele tocar em Enviar PDF daquele orçamento (no editor ou nos Salvos), ela já aparece, com o aviso "Esta é a mensagem que você salvou". No celular, o compartilhamento direto também leva a mensagem salva.
- Se depois os dados mudarem (valor, validade, nome do cliente...), a mensagem salva teria o valor antigo, então o app refaz a mensagem automática e avisa: "Os dados do orçamento mudaram depois que você salvou a mensagem, então ela foi refeita."
- "Voltar ao texto original" aparece quando a mensagem está diferente da automática. Salvar com o quadro vazio também volta ao texto original. "Duplicar" não leva a mensagem salva para a cópia.
- Os botões de envio sempre usam o texto que está no quadro, salvo ou não.

## Atualização (03/11/2026): botão Imprimir (versão 73)

Marcos perguntou se dá para imprimir o PDF.
- Antes já dava pelo arquivo: no notebook, Enviar PDF salva o PDF na pasta Downloads; abrindo o PDF no Chrome, Ctrl+P imprime.
- Agora tem o botão **Imprimir** (com desenho de impressora) no cartão de cada orçamento salvo (depois do Ver PDF), no cartão de cada recibo salvo, e na barra de baixo do Ver PDF (Fechar, Imprimir, Enviar PDF).
- Como funciona: o app desenha cada folha do PDF numa imagem nítida (uns 225 pontos por polegada, com o pdf.js) e abre a janela de imprimir do navegador. Só as folhas vão para o papel, uma por folha A4, sem a tela do app. No celular abre a tela de imprimir do Android (impressora ou Salvar como PDF).
- O nome sugerido ao escolher "Salvar como PDF" é o nome do arquivo (ex.: Orcamento-0001-Rosangela). Depois de imprimir, o próximo toque na tela volta tudo ao normal.
- Sem internet para o pdf.js: aparece "Não deu para preparar a impressão. Verifique a internet, ou use Enviar PDF e imprima o arquivo salvo." Dentro de outra página (ex.: no Claude), se a janela não abrir, o app avisa para abrir pelo site.

## Atualização (04/11/2026): pesquisa no Obs / Pré-contrato (versão 74)

Marcos pediu um campo de pesquisa ao lado do título "Obs / Pré-contrato", para achar palavras ou frases no contrato (ex.: "prazo de entrega").
- Ao lado do título tem o campo "Pesquisar no contrato" (com lupa). No celular ele fica logo abaixo do título.
- Enquanto digita, o app acha a palavra ou frase, rola o quadro do contrato e a página até ela ficar visível, e pinta o fundo: a atual em laranja, as outras em amarelo (no tema escuro, laranja escuro e dourado).
- Mostra "1 de 2" e as setas para a anterior e a próxima. Enter vai para a próxima (Shift+Enter para a anterior), Esc limpa. "Não achei" quando não existe.
- Não liga para maiúsculas, acentos ("orcamento" acha "ORÇAMENTO") nem para quebra de linha no meio da frase. Precisa de pelo menos 2 letras.
- A pesquisa não muda o texto. Se o contrato for editado com a pesquisa ativa, as marcas acompanham.
- As versões de 03/11 feitas pelo Marcos em outra conversa (desconto por tipo: mão de obra, material ou os dois; foto da assinatura também no cliente e no recibo) continuam valendo; elas ficaram com o número 73.

## Próximos passos

Veja "O que falta" no Panorama, no começo deste arquivo.

## Atualização (23/11/2026): recibo só da mão de obra (versão 75)

- **Pedido do Marcos:** o cliente paga o material direto na loja. O Marcos recebe só a mão de obra (que é igual ao valor do material). Dessa mão de obra, 50% na entrada e 50% na entrega. O recibo estava calculando a porcentagem sobre o valor total (material + mão de obra), e o texto falava do "valor total".
- **Agora,** todo recibo feito a partir de um orçamento tem no alto "Este recibo é sobre: **Só a mão de obra** | Valor total". Começa em **Só a mão de obra**.
  - A base é a mão de obra do orçamento, já com o desconto que cair sobre ela (desconto só na mão de obra sai inteiro dela; desconto em material + mão de obra sai de cada um na proporção; desconto só no material não mexe nela).
  - O primeiro recibo já vem como **Entrada de 50% da mão de obra** (ex.: orçamento de R$ 9.928,56, mão de obra R$ 4.964,28, entrada R$ 2.482,14). Os botões 20/30/40/50% e "Outra" valem sobre a mão de obra ("Porcentagem da mão de obra").
  - "Fazer recibo do saldo da mão de obra (R$ ...)" e o Saldo final contam só o que falta da mão de obra. O "A receber" da tela inicial também.
  - O "Referente a" fica assim: "Entrada de 50% (R$ 2.482,14) do valor da mão de obra de R$ 4.964,28 da fabricação de conjunto de cozinha (orçamento nº 0004)." Não fala mais do valor total.
  - No PDF, a tabela do recibo mostra "Mão de obra do orçamento", "Recebido antes deste recibo", "Este recibo" e "Falta receber da mão de obra".
  - **Valor total** continua disponível num toque para quem vende material e mão de obra juntos. Recibos antigos continuam como eram (valor total) até tocar em "Só a mão de obra", que refaz o valor e o texto.
- **Texto repetido corrigido:** o campo virou "Fabricação de (só o nome do móvel)", ex.: "conjunto de cozinha". Se for colada uma frase inteira (ex.: "Referente a primeira parcela do valor da mão de obra de fabricação conjunto de cozinha..."), o texto usa só o que vem depois de "fabricação" e aparece embaixo do campo o que entrou no texto.

## Atualização (23/11/2026): comprovante do pagamento no recibo (versão 76)

- **Pedido do Marcos:** um lugar no recibo para guardar o comprovante (print do Pix, foto ou PDF).
- **Agora,** no fim do quadro Pagamento do recibo tem **Comprovante do pagamento** com o botão **Anexar comprovante** (aceita foto, print ou PDF).
  - Depois de anexar aparece a miniatura (ou "PDF"), o nome, o tamanho e a data, com **Ver comprovante**, **Trocar comprovante** e **Remover** (toque duas vezes para remover).
  - Num recibo já salvo, o comprovante fica guardado na hora. Num recibo novo, é só tocar em Salvar.
  - Na lista de recibos salvos, o cartão de quem tem comprovante ganha o botão **Comprovante**.
  - **Ver comprovante** abre a imagem ou o PDF em tela cheia (toque para aumentar). O botão "Enviar ou salvar" manda o arquivo pelo WhatsApp ou salva no aparelho.
  - Fotos são reduzidas (no máximo 1800 pontos no lado maior), para não encher a memória do navegador. Arquivo de até 8 MB.
  - O comprovante **não vai** no PDF do recibo do cliente. É só para o Marcos guardar.
  - Fica guardado neste aparelho e vai junto na **cópia de segurança** (e volta ao restaurar). Ao excluir o recibo, o comprovante sai junto.
- **50% mais fácil de ver:** quando o valor da entrada ou parcela foi digitado à mão, a linha embaixo das porcentagens agora diz, por exemplo: "Valor digitado: 48,5% da mão de obra. Para usar 50% (R$ 2.482,14), toque em 50%." (caso do recibo 0004).

## Atualização (23/11/2026): demonstrativo do que falta pagar e recibo novo a partir de um salvo (também versão 76)

- **Pedido do Marcos:** quando o cliente pede mais coisas, o orçamento aumenta e a entrada já paga não dá mais 50%. Ele quer ver, ao digitar o valor, quanto é o total, quanto já foi pago e quanto falta, e que o próximo recibo já venha com o que falta.
- **Demonstrativo na tela:** no alto de todo recibo ligado a um orçamento aparece um quadro que muda a cada número digitado: **Total da mão de obra** (100%), **Já pago antes**, **Este recibo**, **Total pago** e **Falta pagar**, cada um com a porcentagem (ex.: 2.407,49 = 48,5%; falta 2.556,79 = 51,5%).
  - "Já pago antes" conta só os recibos de número menor; abrir um recibo antigo mostra a conta como era naquele dia.
  - Se o orçamento mudou depois do recibo (o cliente pediu mais coisas), o quadro avisa "O orçamento mudou depois: a mão de obra agora é R$ ..." com o botão **Usar o valor novo neste recibo**.
  - "Fazer recibo do saldo" usa o valor de agora do orçamento.
- **No PDF do recibo:** a tabela mostra Total da mão de obra, Já pago antes deste recibo, Este recibo, Total pago até agora e **Falta pagar da mão de obra** (em negrito), com as porcentagens.
- **Recibo salvo não muda por engano:** ao abrir um recibo já salvo aparece "Este recibo já foi salvo. Se mudar o valor, o tipo ou a porcentagem, o app faz um recibo novo para o mesmo cliente, e este fica como foi enviado."
  - Mexer no valor, no tipo, na porcentagem ou em "Só a mão de obra / Valor total" cria na hora um **recibo novo** com o mesmo cliente (nome, CPF, telefone, e-mail), o mesmo orçamento, o "Fabricação de" e a forma de pagamento, e já com o que falta pagar. O aviso muda para "Recibo novo, feito a partir do recibo nº 0004 (que continua salvo como foi enviado). Confira o valor e toque em Salvar." Ao salvar, ele ganha o número seguinte.
  - Digitando um valor menor que o que falta, o tipo vira Parcela; o que falta todo, Saldo final (até escolher o tipo à mão).
  - Corrigir nome, CPF, texto ou assinatura continua mudando o próprio recibo.

## Atualização (23/11/2026): comprovante direto do WhatsApp no notebook (versão 77)

- **Problema do Marcos:** no notebook, Anexar comprovante abre as pastas do computador, mas o comprovante está dentro da conversa do WhatsApp.
- **Agora, no notebook:**
  - **Colar:** no WhatsApp (site ou aplicativo), clique com o botão direito na imagem, escolha **Copiar imagem** e, no recibo, toque em **Colar comprovante** ou aperte **Ctrl+V** em qualquer lugar do recibo. Colar texto num campo continua normal.
  - **Arrastar:** arraste a imagem (ou o PDF) da conversa do WhatsApp até o quadro "Comprovante do pagamento"; o quadro fica com borda tracejada enquanto arrasta.
  - Embaixo dos botões aparece essa explicação curta.
- **No celular:** a explicação diz para salvar a imagem no WhatsApp (⋮ → Salvar) e escolher na galeria, pasta WhatsApp Images. (Mandar direto do WhatsApp para o app pelo "Compartilhar" do celular fica para depois, se ele quiser.)

## Atualização (23/11/2026): recibo dos materiais comprados fora (versão 78)

- **Pedido do Marcos:** um terceiro botão ao lado de "Só a mão de obra" e "Valor total": **Materiais comprados fora**.
- **Para que serve:** os itens "Comprar fora" do orçamento são materiais que o Marcos compra para o cliente, e o cliente paga a ele. Agora dá para fazer o recibo só desse valor.
- **Como fica:** "Este recibo é sobre: Só a mão de obra | Materiais comprados fora | Valor total".
  - Base = soma dos itens "Comprar fora" do orçamento. O primeiro recibo vem como Pagamento total (o valor todo); se já houver recibo dos comprados fora, vem o que falta (Saldo final). Também dá para fazer Entrada/Parcela com porcentagem.
  - Conta separada: o quadro mostra "Total dos materiais comprados fora", já pago, este recibo, total pago e falta pagar só desses recibos. Os recibos da mão de obra não entram nessa conta, e os dos comprados fora não diminuem o saldo da mão de obra.
  - "Referente a": "Pagamento de 100% do valor dos materiais comprados fora de R$ 1.000,00, para a fabricação de conjunto de cozinha (orçamento nº 0001)."
  - No PDF: "Total dos materiais comprados fora" e "Falta pagar dos materiais comprados fora". "Fazer recibo do saldo dos comprados fora (R$ ...)".
  - O "A receber" da tela inicial soma o que falta da mão de obra e o que falta dos comprados fora.
- Tocar no botão num recibo salvo cria um recibo novo (o salvo fica como foi enviado), como nas outras mudanças de valor.

## Atualização (23/11/2026): os três botões sempre funcionam (versão 79)

- **Retorno do Marcos:** ao tocar em "Materiais comprados fora" num orçamento sem itens "Comprar fora", o app recusava ("Este orçamento não tem itens Comprar fora"). Ele: "eu é que decido qual botão vou usar, não o sistema".
- **Agora** os três botões (Só a mão de obra, Materiais comprados fora, Valor total) sempre mudam o recibo, sem mensagem de bloqueio, mesmo se o orçamento não estiver mais nos Salvos.
- Com **Materiais comprados fora** aparece o campo **Valor dos materiais comprados fora (R$)**. Ele vem com a soma dos itens "Comprar fora" (ou vazio, se não houver) e aceita qualquer valor digitado. O quadro, o tipo (Pagamento total, Entrada 50%...), o texto, o PDF, o saldo do próximo recibo e o "A receber" usam o valor do campo.
- Um recibo salvo continua protegido: mudar esse valor cria um recibo novo.

## Atualização (23/11/2026): "Saldo a receber" no quadro do recibo (versão 80)

- **Pedido do Marcos (print com a linha marcada):** trocar "Falta pagar" por **Saldo a receber**, com o valor que falta na mesma linha. No print, num recibo de saldo final, a linha mostrava R$ 0,00 (o que sobra depois do recibo), e ele queria ver o valor que faltava.
- **Agora o quadro (tela e PDF) fica:** Total da mão de obra → Já pago antes → **Saldo a receber** (em destaque: o que faltava antes deste recibo, ex.: R$ 2.556,79 = 51,5%) → Este recibo → Total pago → Saldo depois deste recibo (ex.: R$ 0,00).
- No PDF: "Saldo a receber da mão de obra" (ou "dos materiais comprados fora", ou só "Saldo a receber") em negrito.

## Atualização (26/11/2026): desconto em valor (R$) (versão 81)

- **Pedido do Marcos (print com "Desconto (%)" marcado):** poder digitar o VALOR do desconto e o app fazer a conta.
- **Agora:** embaixo de Mão de obra / Desconto há "Desconto em: **Porcentagem (%)** | **Valor (R$)**". Em Valor (R$) o campo vira "Desconto (R$)": digita o valor e o app calcula a porcentagem, respeitando o "Desconto sobre" (mão de obra, material ou os dois).
- A explicação embaixo mostra, por exemplo: "Desconto de R$ 1.713,51 sobre a mão de obra (R$ 17.135,07) = 10%". Os totais e o PDF mostram "Desconto (10% da mão de obra) − R$ 1.713,51".
- O desconto vai até o valor da base (avisa se passar). Trocar entre % e R$ mantém o mesmo desconto. Trocar o "Desconto sobre" em R$ mantém o valor.
- O app lembra o último modo usado para os próximos orçamentos novos (neste aparelho). Orçamentos antigos seguem em %.
- Campos novos no orçamento: discountMode ("pct" ou "value") e discountValue. Teste: .testes/t83.js.

## Atualização (26/11/2026): "Desconto por indicação" bem visível no PDF (versão 82)

- **Pedidos do Marcos:** (1) o desconto tem que aparecer no PDF (print com a tabela e o quadro dos totais marcados; o texto "Desc. mão de obra (100%)" encostava no valor); (2) "coloque o nome da opção como DESCONTO POR INDICAÇÃO".
- **Nome:** o campo virou "Desconto por indicação (%)" / "Desconto por indicação (R$)", e a explicação, os totais da tela e o PDF usam "Desconto por indicação".
- **PDF, quando há desconto:** a coluna dos totais fica mais larga e, depois da Mão de obra, vem **Valor sem desconto** (negrito) → **Desconto por indicação − R$ ...** (vermelho, negrito) com a porcentagem embaixo, menor ("10% da mão de obra") → VALOR TOTAL. Sem desconto, nada muda e a linha de desconto não aparece.
- **Tela:** os totais mostram as mesmas linhas (Valor sem desconto; Desconto por indicação em vermelho). Sem desconto, a linha some.
- Teste: .testes/t84.js.

## Atualização (26/11/2026): Demonstrativo de pagamentos (versão 83)

- **Pedido do Marcos (prints do topo do orçamento e do PDF "ORÇAMENTO Nº"):** no acerto final ele mostrava ao cliente os valores pagos usando a tela do Orçamento (itens como "CRÉDITO LANÇADO COMPENSADOS PEREIRA..."). Quer uma opção separada, parecida com o orçamento, para o demonstrativo de toda a negociação: pagamentos, parcelas, material e mão de obra.
- **Onde fica:** terceiro botão no Início, **Demonstrativo de pagamentos** (verde, a cor de "pago"). No alto, as abas **Demonstrativo | Salvos**, como no Orçamento e no Recibo. Cada orçamento salvo ganhou o botão **Demonstrativo**. Numeração própria (nº 0001, 0002...).
- **Como funciona:**
  - **Orçamento:** escolhe o orçamento na lista e entram sozinhos o cliente, o **valor contratado** (mão de obra já com o desconto; material com os comprados fora) e **todos os recibos já feitos dele** (cada recibo vira uma linha: data, tipo, mão de obra ou material, valor). Os valores contratados podem ser mudados (botão "Voltar aos valores do orçamento"). Também dá para fazer sem orçamento.
  - **Pagamentos e créditos:** botões **+ Pagamento** e **+ Crédito na loja** (já vem "Crédito lançado na ..." e Referente a Material). Cada linha: data, valor, tipo (Entrada, Parcela, Pagamento, Saldo final, Crédito na loja), referente a (Mão de obra, Material, Mão de obra + material) e descrição. "×" tira a linha (pede confirmação se tiver valor). Recibo feito depois: aparece "Puxar 1 recibo novo do orçamento".
  - **Resumo:** contratado, pago e saldo da mão de obra, do material e do total, e o quadro final **Saldo a receber**, **Quitado** ou **Saldo a favor do cliente**. A barra de baixo mostra o mesmo valor, com Ver PDF, Salvar e Enviar PDF.
  - Observações (opcional) e assinaturas (a sua, de Meus dados, e a do cliente, opcional; também por foto).
- **PDF:** cabeçalho da empresa com "Nº 0001" ao lado do QR e, logo abaixo do traço, o título grande **DEMONSTRATIVO DE PAGAMENTOS**, com orçamento, período (da primeira à última data) e obra. Tabela dos lançamentos em ordem de data com "Total pago", tabela do Resumo, quadro do saldo, observações, local e data e as assinaturas.
- **Salvos:** cada demonstrativo mostra o total pago e a etiqueta "Saldo R$ ..." ou "Quitado", com Enviar PDF, Abrir, Excluir, Ver PDF e Imprimir. O WhatsApp e o "Salvar mensagem" funcionam como no orçamento e no recibo.
- Entra no rascunho (continua de onde parou, cartão "Demonstrativo em andamento" no Início) e na **cópia de segurança** (salvar e restaurar).
- Dados: localStorage "orc.statements" (ou a coleção "demonstrativos" na conta), profile.nextStatement. Teste: .testes/t85.js.

## Atualização (26/11/2026): Desconto por indicação no Demonstrativo (versão 84)

- **Pedido do Marcos (print do quadro "Valor contratado" com o espaço entre Mão de obra/Material e Total contratado marcado):** "crie um campo desconto por indicação".
- **Agora:** embaixo de Mão de obra e Material há **Desconto por indicação**, igual ao do orçamento: "Desconto em: Porcentagem (%) | Valor (R$)" e "Desconto sobre: Mão de obra | Material | Material + mão de obra". A explicação mostra, por exemplo, "Desconto de R$ 2.000,00 sobre a mão de obra (R$ 17.135,07) = 11,67%".
- Com desconto, o quadro mostra **Valor sem desconto**, **Desconto por indicação (10% da mão de obra) − R$ ...** em vermelho e o **Total contratado** já com o desconto. O Resumo, o saldo e o PDF usam o valor com desconto (a linha da parte com desconto diz "(com desconto)"; no PDF o desconto sai em vermelho antes do Total).
- Escolhendo o orçamento, a mão de obra e o material vêm **sem** o desconto, e o desconto do orçamento vem no campo novo (mesmo modo, % ou R$, e a mesma base). Demonstrativos salvos na versão 83 continuam iguais (desconto zero).
- Campos: contract.discMode ("value"|"pct"), discount, discPct, discOn ("labor"|"material"|"total"). Teste: .testes/t86.js.

## Atualização (26/11/2026): "Saldo materiais comprados fora" no Resumo (versão 85)

- **Pedido do Marcos (print do Resumo, linha Saldo do Material marcada):** "coloca saldo materiais comprados fora".
- **Agora:** quando o que falta do material é dos itens "Comprar fora" do orçamento (saldo do material maior que zero e até o valor dos comprados fora), a linha diz **Saldo materiais comprados fora** em vez de "Saldo". No PDF, o saldo do Material sai numa linha própria, "Saldo materiais comprados fora", logo abaixo de Material. Com saldo zero, ou maior que os comprados fora, continua "Saldo".
- O valor dos comprados fora fica guardado no demonstrativo (contract.outside) quando vem do orçamento. Teste: .testes/t87.js.

## Atualização (26/11/2026): "Saldo materiais comprados fora" sempre que falta material (versão 86)

- **Retorno do Marcos:** no demonstrativo dele ainda aparecia só "Saldo" (o demonstrativo não estava ligado a um orçamento com itens Comprar fora, então a regra da v85 não valia).
- **Agora:** sempre que o saldo do Material for maior que zero, a linha diz **Saldo materiais comprados fora** (tela e PDF). Saldo zero continua "Saldo".

## Atualização (26/11/2026): Material antes da Mão de obra no Resumo (versão 87)

- **Pedido do Marcos (print do PDF):** "inverter essa sequência, colocar primeiro o valor do material depois o de mão de obra com desconto".
- **Agora:** no Resumo do Demonstrativo (tela e PDF) vem primeiro **Material** (e a linha "Saldo materiais comprados fora"), depois **Mão de obra (com desconto)**.

## Atualização (26/11/2026): nova ordem do Resumo (versão 88)

- **Pedido do Marcos (print do Resumo do PDF):** "1 total de material, 2 materiais comprados fora, 3 total mão de obra, 4 total mão de obra com desconto, 5 desconto na mão de obra por indicação, 6 saldo material comprado fora".
- **Agora (tela e PDF):** Total de material (contratado e pago) → Materiais comprados fora (o valor dos itens Comprar fora) → Total mão de obra (sem desconto) → Total mão de obra com desconto (contratado, pago e saldo) → Desconto na mão de obra por indicação (10%) em vermelho → Saldo materiais comprados fora → Total (contratado, pago, saldo) → quadro Saldo a receber.
- Sem desconto, a mão de obra vem numa linha só ("Total mão de obra" com pago e saldo). Sem itens Comprar fora, a linha 2 não aparece. A linha "Valor sem desconto" saiu (o Total mão de obra já mostra o valor antes do desconto). As linhas saem de stmRows(), igual para a tela e o PDF.

## Atualização (26/11/2026): desconto logo abaixo do Total mão de obra (versão 89)

- **Pedido do Marcos (print do Resumo):** "coloque o desconto na mão de obra por indicação uma linha acima", para fazer sentido para quem lê.
- **Agora (tela e PDF):** Total de material → Materiais comprados fora → Total mão de obra → **Desconto na mão de obra por indicação** → Total mão de obra com desconto → Saldo materiais comprados fora → Total.

### v90 (26/11/2026) - Forma de pagamento e parcelado no demonstrativo
- Cada lançamento do Demonstrativo tem "Forma de pagamento": dinheiro, Pix, cartão de débito, crédito à vista,
  crédito parcelado, transferência, boleto ou cheque. Recibos puxados do orçamento já trazem a forma do recibo.
- No "Cartão de crédito parcelado" aparecem "Parcelas" e "Taxa e juros (%)" (campo editável em cada lançamento; o
  próximo parcelado já vem com a última taxa usada). O app mostra N x de R$, acréscimo e total com juros, e o aviso
  "no pagamento parcelado no cartão há incidência de juros e taxas da operadora do cartão".
- Os juros ficam com a operadora: não mudam o valor lançado, o total pago nem o saldo.
- PDF: coluna "Tipo / forma" (ex.: "Crédito na loja / Crédito 10x") e um quadro "PAGAMENTO PARCELADO NO CARTÃO" com as
  parcelas, a taxa e o aviso em vermelho. Teste: .testes/t88.js.

### v91 (26/11/2026) - Materiais extras (comprados por mim) no demonstrativo
- Seção nova abaixo de "Pagamentos e créditos": material que faltou e o Marcos comprou na fabricação. Cada um tem data,
  nº da nota / loja, descrição e valor. O total soma no total contratado e no saldo a receber.
- "Referente a" dos pagamentos ganhou "Materiais extras" para lançar o reembolso do cliente.
- Resumo: linha "Materiais extras (comprados por mim)" antes do Total. PDF: tabela própria com as notas e o total,
  e a foto de cada nota numa página no fim.
- Colar do WhatsApp: quadro pontilhado (toque e segure, Colar) e botão "Colar". Texto preenche valor (depois de
  "total" ou o maior R$), nº da nota e descrição; foto/print/PDF vira a foto da nota (IndexedDB, entra na cópia de segurança).
  Teste: .testes/t89.js.

### v92 (27/11/2026) - Desconto na mão de obra de fabricação no recibo
- Campo novo "Desconto na mão de obra de fabricação (R$)" no recibo, abaixo de Valor / Forma de pagamento. O Marcos
  digita o desconto em R$ e o app mostra a % ("R$ 500,00 = 10% de R$ 5.000,00. Valor recebido: R$ 4.500,00").
- Com desconto, o campo de valor passa a se chamar "Valor antes do desconto". O valor grande, o valor por extenso, a barra
  de baixo, a lista de Salvos, a mensagem do WhatsApp e o "Recebido no mês" usam o valor recebido (valor menos desconto).
- O "Referente a" automático termina com ", com desconto na mão de obra de fabricação de R$ 500,00 (10%)".
- PDF: a importância é o valor recebido; quadro Valor antes do desconto / Desconto (x%) em vermelho / Valor recebido.
- As contas de saldo (já pago, saldo a receber, próximo recibo, demonstrativo) contam o valor antes do desconto, porque
  o desconto também quita a dívida. Na tabela do orçamento a linha é "Este recibo (quitado, com o desconto)".
- Campo receipt.discount (R$). Teste: .testes/t92.js.

### v93 (27/11/2026) - PDF do recibo: forma de pagamento não invade a caixa do valor
- Marcos mostrou o PDF com "FORMA DE PAGAMENTO" encostando em "VALOR RECEBIDO". Colunas Data / Tipo / Forma mais juntas
  (M, M+30, M+64), caixa do valor mais estreita (54 mm) e cada texto diminui a letra se não couber na coluna (fitText).
  Conferido com "Transferência bancária", "Entrada (33,33%)" e R$ 100.000,00. Teste: .testes/t93.js.

### v94 (27/11/2026) - Botão "Ver PDF" na barra do recibo
- Marcos: "é importante ver o PDF antes de enviar". Botão Ver PDF ao lado de "Valor do recibo" (#rbar-view), igual ao do
  orçamento e do demonstrativo. Mostra a folha como está agora, sem salvar e sem gastar número; na folha dá para Fechar,
  Imprimir ou Enviar PDF (faz o mesmo que Enviar recibo). No celular fica na linha do valor, à direita. Teste: .testes/t94.js.

### v95 (16/12/2026) - Ícones separados de Orçamento e Recibo + atalhos no ícone
- Pedido do Marcos: "criar ícones de acesso separado pelo celular, tipo quero acessar só o recibo, ou só orçamento".
- **Atalhos:** segurar o dedo no ícone do app mostra "Novo orçamento", "Novo recibo" e "Demonstrativo de pagamentos"
  (manifest.webmanifest "shortcuts", URLs ./?abrir=orcamento&novo=1, ./?abrir=recibo&novo=1, ./?abrir=demonstrativo).
  Dá para arrastar cada atalho para a tela como um ícone.
- **Ícones separados:** abrir https://marcospaulo869.github.io/ta-na-mao/orcamento/?app=orcamento (ou ?app=recibo) no
  Chrome e "Adicionar à tela inicial / Instalar app". O script no head troca o manifesto para manifest-orcamento ou
  manifest-recibo (id próprio, ícone verde-azulado ou laranja com o selo e o nome, start_url ./?app=...).
  Mesmo endereço = mesmos dados, mesma senha e mesma cópia de segurança.
- openFromIcon(): ?app=/?abrir= abre a lista da função (Salvos, Recibos, Demonstrativos); &novo=1 abre um em branco,
  mas se houver um não salvo ele continua aberto e aparece um aviso. O Início fica como primeiro passo do voltar.
  Só na primeira abertura (recarregar volta para a tela em que estava). Se pedir a senha, abre a função depois de entrar.
- Ícones em img/icone-orcamento-*.png, img/icone-recibo-*.png, img/icone-demonstrativo-96.png. Teste: .testes/t95.js.

### v96 (16/12/2026) - Ícones separados em pastas próprias
- Marcos: o Chrome não quis instalar o segundo ícone, "diz que já está instalado". Com tudo na pasta orcamento/ o
  Chrome do Android acha que é o mesmo app já instalado.
- Agora cada ícone tem a sua pasta, fora de orcamento/: https://marcospaulo869.github.io/ta-na-mao/icone-orcamento/ e
  https://marcospaulo869.github.io/ta-na-mao/icone-recibo/ . A página da pasta carrega o mesmo orcamento/index.html
  (fetch + document.write com <base href="../orcamento/">), então é o mesmo app, mesmos dados e mesma senha, e nada
  precisa ser copiado quando o app muda. window.ICON_APP vem da pasta e troca o manifesto (scope e id da pasta).
- O link antigo ?app=orcamento|recibo leva para a pasta nova. Atalhos de segurar o dedo continuam iguais.
  Teste: .testes/t96.js (precisa de servidor http: python3 -m http.server na pasta acima de ta-na-mao).

## v97 (18/12/2026) - Demonstrativo: materiais comprados fora em conta separada da mão de obra
- Pedido do Marcos: lançar "materiais comprados fora" (vidros, espelhos...) sem descontar do saldo da mão de obra, com
  etapas: valor do projeto, material da loja (Compensados Pereira, nome editável), compras em outras lojas ao longo da obra.
- "Valor do projeto": Mão de obra, Material na loja, Loja do material (contract.store), Comprar fora previsto
  (contract.outside; contract.material continua sendo a soma loja + fora).
- Novo tipo de lançamento "Materiais comprados fora" (botão verde "+ Materiais comprados fora"), com campo Loja (l.store).
  Ele e o "Crédito na loja" ficam sempre "Referente a: Material" (campo travado).
- Resumo: Material na loja / Materiais comprados fora / Total de material (previsto, comprado/pago, falta comprar ou
  comprado além do previsto); Mão de obra (contratado, pago, saldo da mão de obra); extras; Total do projeto (sem saldo
  misturado). "Saldo a receber" (barra, PDF, mensagem) = só mão de obra + materiais extras; linha à parte diz o material.
- Lançamentos "Mão de obra + material" (recibo do valor total) são divididos na proporção do contratado.
- Teste: .testes/t97.js.
