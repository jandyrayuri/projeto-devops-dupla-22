# Projeto DevOps: 22

Site: https://jandyrayuri.github.io/projeto-devops-22/ (status em /status.html)
Imagem: ghcr.io/jandyrayuri/projeto-devops-22

## O fluxo completo
Quando enviamos alterações com `git push` ou publicamos uma tag `v*`, o GitHub Actions aciona os workflows automáticos. Primeiro, a pipeline instala as dependências e executa os testes com `pytest`. Se os testes passarem, o site estático com o `status.html` é publicado no GitHub Pages e a imagem versionada da API é construída e enviada para o `ghcr.io`. Por fim, baixamos a tag desejada com `docker pull` e subimos o contêiner no Codespace com `docker run` mapeando a porta configurada.

## Linha do tempo
- **v1:** Publicação da versão inicial funcional da API como imagem versionada `v1` no `ghcr.io`, com testes aprovados e página `status.html` ativa.
- **v2:** Alteração da porta de escuta da API em `app/app.py` (commit `c772ffb`) e publicação da tag `v2`; os testes passaram, mas o `curl` falhou por incompatibilidade de porta.
- **v3:** Reversão do commit com `git revert` (`f545492`, merge `4f3da53`) e publicação da tag `v3`, restaurando o serviço na porta correta e atualizando o `status.html`.

## O que os testes não pegaram
Os testes executaram chamadas diretas via cliente de teste do Flask, sem subir um servidor HTTP real nem validar o mapeamento de portas de rede do contêiner. Para detectar essa falha antes da publicação, adicionaríamos um teste de integração no pipeline que iniciasse o contêiner (ou o servidor na porta esperada) e fizesse uma requisição HTTP real ao endpoint `/saude`.

## Quem fez o quê
Como aluno A (dono do repositório, dupla 22, usuário `jandyrayuri` e porta `5007`), configurei o workflow da página de status em `.github/workflows/pages.yml`, conferi a visibilidade da imagem no `ghcr.io`, realizei o rollback no repositório via `git revert` para gerar a versão `v3` e estruturei a versão inicial deste `README.md`.

A completar pelo aluno B
