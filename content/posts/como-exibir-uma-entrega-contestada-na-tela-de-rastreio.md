---
title: Como exibir uma entrega contestada na tela de rastreio
authors: Deividh Vianei Ramalho de Sá
type: post
date: 2026-12-14
excerpt: Um exemplo em JavaScript para separar a hora da entrega, a atualização da loja e o aviso ao cliente sem perder o protocolo da contestação.
categories:
  - JavaScript
  - Front-end
---

Quando a transportadora informa uma entrega e o cliente contesta o recebimento, a interface precisa preservar os dois fatos. Mostre a hora atribuída à entrega, identifique a fonte e abra um histórico separado para a reclamação. O usuário precisa conseguir voltar ao protocolo sem perder o rastreio.

## Um erro que começa no rótulo

Considere um exemplo fictício. O evento indica 14h05 e a loja importa a atualização às 14h18. A notificação sai às 14h21. Se o componente exibir o horário da última atualização ao lado da palavra “entregue”, o morador pode pedir que a portaria procure a caixa no intervalo errado.

## Um modelo mínimo para a tela

O exemplo em JavaScript separa os instantes já convertidos para a mesma hora local. Em produção, preserve também a data e o fuso na origem. Aqui o objetivo é testar os rótulos com dados fictícios.

~~~js
const pedido = {
  entregaInformada: "14h05",
  atualizadoNaLoja: "14h18",
  avisoEnviado: "14h21",
  contestacao: { abertaEm: "15h07", protocolo: "EX-42" }
}

function historico(pedido) {
  const linhas = [
    ["Entrega informada pela transportadora", pedido.entregaInformada],
    ["Atualização na loja", pedido.atualizadoNaLoja],
    ["Aviso enviado", pedido.avisoEnviado]
  ]
  const registro = pedido.contestacao
  if (registro) {
    linhas.push(["Contestação " + registro.protocolo, registro.abertaEm])
  }
  return linhas.filter(([, hora]) => hora)
}
~~~

## Três testes de interface

1. No objeto de teste, apague a hora da entrega. A linha deve desaparecer e a tela deve manter o horário da atualização com o rótulo original.
2. Abra uma contestação. Confira se o protocolo e a entrega informada continuam acessíveis ao mesmo tempo.
3. Remova a contestação do exemplo. Confira se o componente continua exibindo os eventos de transporte sem inventar uma reclamação.

Uma equipe que desenha o atendimento de uma loja virtual também precisa prever a confirmação do recebimento da demanda pelo mesmo meio e acompanhar o prazo de manifestação de até cinco dias previsto no art. 4º do [Decreto nº 7.962/2013](https://www2.camara.leg.br/legin/fed/decret/2013/decreto-7962-15-marco-2013-775557-publicacaooriginal-139266-pe.html). O registro local do clique só indica uma ação do usuário. Exiba a confirmação quando o serviço acusar o recebimento.

Para testar o passo seguinte, consulte o [guia do Pereira & Sá sobre opções do consumidor](https://pereiraesa.com/compra-online-nao-entregue/) em caso de recusa ao cumprimento da oferta. Uma tela de ajuda pode preservar o histórico e permitir que o consumidor explique qual providência deseja.

*A redação deste artigo contou com o uso de inteligência artificial.*

*Deividh Vianei Ramalho de Sá — OAB/PR 47.797.*
