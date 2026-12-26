# Busca evolutiva AutoDL

Este consumidor chama somente o validator `tl-autodl-evolutionary-search` do novo suite reutilizável Transfer-Learning.

A fonte upstream é `Transfer-Learning/python/autodl/evolutionary_search.py` no commit `400dfc0533c7026a6927762a875cdf8aa2b67516`. O check é exclusivamente `python -m py_compile`: verifica sintaxe/bytecode; não importa o arquivo, não executa a função e não confirma comportamento.

O caller está limitado a `workflow_dispatch` até que o proprietário publique `.github/workflows/transfer-learning-validation-suite.yml`. A referência `@main` é provisória e deve ser trocada pelo SHA imutável do commit que contém o suite antes do primeiro dispatch.
