# Rosa Chique PDV — distribuição

Canal oficial de pacotes de instalação e atualização do Rosa Chique PDV.

Os pacotes são disponibilizados na seção **Releases**. Cada versão contém um ZIP e o manifesto `rosa-update.json`, assinado com Ed25519. A instalação compara a assinatura com sua chave pública previamente confiada e confere o SHA-256 do pacote.

O repositório de desenvolvimento é privado. Este canal não contém banco, backups, contratos, certificados fiscais ou credenciais. O aplicativo compilado distribuído pode ser inspecionado; o acesso público ao download não concede licença de uso ou direitos de redistribuição. Componentes de terceiros mantêm suas próprias licenças.

**Estado atual:** emissão fiscal real e importação de XML de compras ainda em desenvolvimento. A versão técnica 0.2.4 não representa homologação fiscal nem conclusão da implantação. Prereleases não são instaladas automaticamente pelo canal estável.

As atualizações preservam a instalação anterior, preparam dependências, fazem backup consistente e validam migrações em cópia. Na loja, use `Atualizar pelo GitHub.cmd`, com o caixa fechado. O processo pede confirmação antes de interromper o PDV.
