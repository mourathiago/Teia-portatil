# Teia

**OSINT, Threat Intelligence & Cyber Investigations**

Ferramenta de análise de vínculos (grafo) para investigações de OSINT e Threat Intelligence, no estilo Maltego. Você usa as **suas próprias chaves de API**. Aplicativo para Windows, sem instalação.

## Recursos

- Grafo interativo: domínios, IPs, hashes, URLs, e-mails, atores de ameaça, vítimas e países.
- Consultas em VirusTotal, Shodan, AlienVault OTX, AbuseIPDB, GreyNoise, IPinfo, Hunter e RDAP.
- Busca por atores de ameaça (ex.: Play, Everest, Lazarus) e por vítimas, por nome ou país, com ransomware.live, RansomLook e MITRE ATT&CK.
- Relatórios em HTML: técnico e executivo.
- Salvar e abrir investigações, com cópia automática.
- Botão **APIs** para cadastrar as chaves dentro do programa.

## Como usar

1. Abra a aba **Releases**, à direita, e baixe o `Teia-portatil.exe`.
2. Dê dois cliques no arquivo. Não precisa instalar nada.
3. Clique em **APIs** e cole as suas chaves. Fontes como RDAP, MITRE ATT&CK e ransomware.live funcionam sem chave.

> **Aviso do Windows:** o programa não tem assinatura digital paga, então o Windows pode mostrar "O Windows protegeu seu computador". Clique em **Mais informações** e depois em **Executar mesmo assim**.

## Privacidade e segurança

- As chaves ficam só no seu computador, em `%APPDATA%\Teia`. Nada é enviado para este repositório nem para terceiros, além das consultas que você mesmo faz às APIs.
- O servidor interno do programa escuta apenas em `127.0.0.1`.

## Aviso legal

Use somente em investigações autorizadas e de acordo com os termos de cada API e com a legislação aplicável.

## Verificação de integridade

Arquivo: Teia-portatil.exe
SHA-256: bcd923223becdc92aab74cee54fa95e25664b896fff31f325fe6d2e0084d0fab

Para conferir no Windows (PowerShell):
Get-FileHash .\Teia-portatil.exe -Algorithm SHA256

## Autor

Thiago Moura
