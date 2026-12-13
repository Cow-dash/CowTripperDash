# Como contribuir 🐄

Valeu por querer ajudar o Cow Tripper Dash. É um projeto de motociclista pra motociclista, feito
por voluntários. Toda ajuda conta, de corrigir um bug a testar na estrada.

## Pegar uma tarefa

1. Olhe as [issues abertas](https://github.com/Cow-dash/CowTripperDash/issues). As marcadas
   **`good-first-issue`** são boas pra começar; **`help-wanted`** é onde a gente mais precisa de mão.
2. **Comente na issue** dizendo que vai pegar, pra duas pessoas não fazerem a mesma coisa.
3. Dúvida sobre a issue? Pergunte na própria issue.

Os rótulos ajudam a achar seu canto: `bug`, `feature`, `enhancement`, `android`, `pod` (Tripper Pod),
`core` (lógica).

> A **lógica de navegação, rota, radar e protocolos** vive no núcleo separado
> [`cowTripperHeart`](https://github.com/Cow-dash/cowTripperHeart) (Kotlin Multiplatform, Apache-2.0).
> Se a sua ideia é de lógica (rota, busca, radar, Pod), a issue provável é lá. Aqui é o app Android.

## Enviar a mudança

1. Faça um fork e um branch com nome curto (`fix/mapa-tela-apagada`, `feat/rotas-alternativas`).
2. Mudança pequena e focada é melhor que uma gigante. Se corrigir um bug, descreva como reproduzir.
3. Mensagens de commit no estilo [Conventional Commits](https://www.conventionalcommits.org/pt-br/)
   (`fix:`, `feat:`, `docs:`...), em português, tudo bem.
4. Abra o Pull Request ligado à issue (`Closes #NN`) e diga o que testou (emulador, aparelho, moto).

## Testar

O ideal é testar no aparelho e, quando der, na moto com o painel. Sem a moto, o emulador Android já
ajuda a validar a interface e a navegação. Configure a rota **com a moto parada**.

## Regras da casa

- Projeto independente, **sem vínculo com a Royal Enfield** (ver o README). Não use marcas de terceiros
  como se fossem do projeto.
- Nada de chave, token ou segredo no código ou no histórico.
- Respeito no trânsito e no repositório: a atenção na estrada vem primeiro.

Licença: [GPL-3.0](LICENSE). Ao contribuir, você concorda em licenciar sua contribuição sob os mesmos termos.
