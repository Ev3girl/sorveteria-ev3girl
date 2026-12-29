# Sorveteria Ev3girl 🍦

API simples que devolve uma frase aleatória entre 100 opções (50 tradicionais e 50 caóticas).

## Publicar gratuitamente com Vercel

1. Envie esta pasta para um repositório novo no GitHub.
2. Entre em https://vercel.com/ e escolha **Continue with GitHub**.
3. Clique em **Add New → Project** e importe o repositório `sorveteria-ev3girl`.
4. Clique em **Deploy**. Não precisa alterar configurações.
5. Quando terminar, seu endereço será parecido com `https://NOME-DO-PROJETO.vercel.app/api/sorvete`.

## Comando no StreamElements

Crie o comando `!sorvete` com esta resposta:

`$(customapi https://SEU-ENDERECO.vercel.app/api/sorvete)`

Troque `https://SEU-ENDERECO.vercel.app` pelo domínio real exibido pela Vercel.

## Testar

Abra o endereço `/api/sorvete` no navegador. Atualize a página algumas vezes para receber frases diferentes.

A API responde em texto simples e desativa cache para que o sorteio seja feito novamente a cada chamada.
