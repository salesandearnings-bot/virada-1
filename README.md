# Você é o ganhador

Site de uma página que sorteia 6 números de 1 a 60. Tema preto e dourado, pensado para celular.

## Arquivos

- `index.html`: o site inteiro (HTML, CSS e JavaScript no mesmo arquivo).
- `vercel.json`: configuração da Vercel.
- `.gitignore`: evita subir arquivos de ambiente e chaves.

## Publicar no GitHub e na Vercel

1. Crie um repositório no GitHub e envie estes arquivos para a raiz dele.
2. Na Vercel, clique em "Add New > Project" e escolha o repositório.
3. Deixe o "Framework Preset" como "Other". Não precisa de build.
4. Clique em "Deploy". Depois, em "Settings > Domains", ligue o seu domínio.

## Estado atual do pagamento

O botão "Pagar R$ 8,99" é só um teste: a liberação fica salva no navegador
e nenhuma cobrança real acontece. Antes de vender, é preciso ligar o gateway
de pagamento e confirmar o pagamento no servidor. Sem isso, qualquer pessoa
consegue liberar os números sem pagar.

Plano para a versão com cobrança real:

1. O botão cria uma cobrança Pix no gateway e mostra o QR Code.
2. O gateway avisa uma função na Vercel (pasta `api/`) quando o pagamento é aprovado.
3. A função guarda o pedido como pago.
4. A página pergunta à função se o pedido está pago, e é a função que sorteia os números.

As chaves do gateway ficam em "Settings > Environment Variables" da Vercel,
nunca dentro do `index.html`.

## Teste local

Abra o `index.html` no navegador. Para refazer o teste de pagamento, coloque
`#reiniciar` no fim do endereço da página.

## Contagem regressiva

A contagem vai até 1º de janeiro de 2027. Para mudar a data, procure
`new Date(2027, 0, 1, 0, 0, 0)` no `index.html`.
