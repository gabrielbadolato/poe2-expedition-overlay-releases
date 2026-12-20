# PoE2 Expedition Overlay

Overlay para a Expedition do Path of Exile 2, só para Windows. Ele lê a tela com o OCR do próprio Windows e mostra, ao lado do texto do jogo:

- nos **Island Rumours**, o tier, a zona e o que tem lá;
- na lista **Runeshape Combinations** do remnant, o preço de cada recompensa (poe.ninja).

Ele só lê os pixels da tela. Não lê a memória do jogo, não envia teclas nem cliques e não usa a área de transferência.

## Como fica

Island Rumours, com o tier e a zona ao lado de cada rumour:

![Etiquetas ao lado dos Island Rumours](imagens/rumours.jpg)

Lista do remnant, com o preço de cada recompensa e uma estrela na mais cara:

![Preços ao lado das recompensas do remnant](imagens/remnant-precos.jpg)

Recompensas "Unique ...", com os únicos mais caros daquele tipo:

![Únicos mais caros de cada tipo](imagens/remnant-unicos.jpg)

## Como instalar

1. Baixe o zip da [versão mais recente](../../releases/latest).
2. Antes de extrair, clique com o botão direito no zip, abra **Propriedades** e marque **Desbloquear**, se a opção aparecer.
3. Extraia numa pasta sua (por exemplo `C:\poe2-expedition-overlay`) e abra o `Iniciar Overlay.bat`.

O `README.md` dentro do zip explica o uso, a configuração e o que fazer se algo não funcionar.

## Atualizações

O overlay avisa quando há versão nova e atualiza com um clique no menu do ícone na bandeja. Cada versão traz o SHA-256 do zip na descrição.

## Avisos

- Ferramenta de uso pessoal, sem vínculo com a Grinding Gear Games. O uso é por conta de cada um.
- Preços e ícones: [poe.ninja](https://poe.ninja). Tiers dos rumours: adaptados da tier list da [ConquestCapped](https://conquestcapped.com/guides/path-of-exile-2/expedition-tier-list/).
