# GernComp

GernComp é um software utilitário desenvolvido pela **MProgram Corp.** com o intuito de facilitar a manutenção completa do computador, fornecendo ferramentas de limpeza profunda de disco, otimização de armazenamento (TRIM e Defrag), desinstalação avançada (Win32 e UWP/MSIX), diagnósticos de rede, ajustes de privacidade e atalhos rápidos para ferramentas essenciais do Windows, tudo em uma interface gráfica moderna e responsiva.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit recomendados). (Obs: Em outras versões do Windows, o GernComp não foi testado!)
- **Permissões**: O aplicativo solicita automaticamente privilégios de Administrador (UAC) para executar tarefas de manutenção de baixo nível do sistema.

O GernComp é um executável nativo, pronto para uso imediato sem instalador.

---

## Funcionalidades

### Limpeza e Espaço em Disco
- **Esvaziar a Lixeira**: Libere espaço removendo permanentemente os itens da lixeira de todas as unidades.
- **Limpar Temp (Windows)**: Exclua arquivos temporários acumulados pelo sistema operacional em `C:\Windows\Temp`.
- **Limpar Temp (Local)**: Limpe os arquivos temporários do usuário corrente em `%TEMP%`.
- **Limpar Prefetch (Windows)**: Exclua arquivos de prefetch do Windows para renovar o cache de execução.

### Armazenamento e Backup
- **Escanear Disco (CHKDSK)**: Realize varreduras profundas em busca de setores defeituosos ou erros no sistema de arquivos.
- **Otimizar Disco (TRIM / Defrag)**: Manutenção inteligente de armazenamento — envio de comando nativo **TRIM** em SSDs para preservar o desempenho e prolongar sua vida útil, e desfragmentação completa de blocos em discos rígidos magnéticos (HDDs).
- **Fazer Backup**: Crie cópias de segurança confiáveis de pastas essenciais para prevenir perdas de dados.
- **Criar Pasta**: Crie rapidamente diretórios e estruturas de pastas organizadas para uso diário.

### Rede e Conectividade
- **Redefinir Winsock**: Restaura o catálogo do Winsock, solucionando problemas críticos de conexão e protocolos corrompidos.
- **Limpar Cache DNS**: Esvazia o cache do resolvedor DNS, corrigindo falhas de navegação e redirecionamentos.
- **Renovar Endereço IP**: Libera e renova concessões DHCP (`ipconfig /release` e `/renew`) em segundo plano para sanar conflitos de IP.
- **Ping, Jitter & Traceroute**: Diagnóstico ICMP nativo com alvos configuráveis, cálculo de perda e jitter, gráfico de latência em tempo real e traceroute visual (TTL 1–30).
- **Monitor de Conexões & Firewall**: Inspeção em tempo real de conexões TCP/UDP (IPv4 e IPv6) por processo, com ações de 1 clique para encerrar processo ou bloquear/desbloquear no Windows Firewall.
- **DNS Benchmark**: Testa Cloudflare, Google, Quad9, AdGuard e ISP em paralelo, aplica o mais rápido na interface ativa e permite restaurar DHCP em 1 clique.

### Desinstalação & Debloat
- **Desinstalador Profundo (Win32)**: Listagem e desinstalação de programas (`HKLM x64`, `HKLM x86` e `HKCU`) com filtro, modo silencioso e varredura de sobras em `%AppData%`, `%LocalAppData%`, `%ProgramData%` e Registro.
- **Debloat UWP / MSIX (WinRT)**: Gerenciamento e remoção nativa de pacotes UWP/MSIX via C++/WinRT `PackageManager` (sem PowerShell), com lista curada de bloatwares e proteção contra remoção de pacotes críticos do sistema.
- **Ponto de Restauração Automático**: Criação nativa de Ponto de Restauração antes de desinstalações e remoções UWP.

### Privacidade & Sistema
- **Privacidade & Serviços**: Ajustes seguros do Windows 10/11 (telemetria, Copilot, Delivery Optimization P2P, ID de publicidade, sugestões Bing, Widgets e serviços opcionais) com snapshots automáticos e **Rollback em 1 clique**.
- **CompactOS Nativo**: Consulta, ativação e desativação da compressão de sistema do Windows com acompanhamento do espaço livre em `C:\`.

### Atalhos Administrativos
- **Abrir CMD**: Abre prompt de comando instantâneo com privilégios de Administrador.
- **Abrir Limpeza de Disco**: Inicia o utilitário nativo de limpeza de disco do Windows (`cleanmgr.exe`).
- **Abrir MRT**: Executa a Ferramenta de Remoção de Software Mal-intencionado da Microsoft.
- **Abrir Serviços**: Acessa diretamente o console de gerenciamento de serviços do Windows (`services.msc`).

---

## Como usar

1. Faça o download do [GernComp v3.3.0](https://github.com/MProgramCorp/GernComp/releases/tag/v3.3.0) (versão mais recente).
2. Execute o arquivo `GernComp.exe` (as permissões administrativas serão solicitadas automaticamente via UAC).
3. Selecione a ferramenta desejada no menu lateral ou na visão geral do sistema.
4. Acompanhe a barra de status e o progresso em tempo real até a conclusão da tarefa.

---

## Contribuição

Contribuições para o projeto são sempre bem-vindas! Se você tiver alguma sugestão, melhoria ou encontrar algum problema:
1. Abra uma **Issue** relatando o caso ou propondo uma nova ferramenta.
2. Envie um **Pull Request** com suas alterações.

---

## Contato

- **Suporte**: [suporte@mprogram.com.br](mailto:suporte@mprogram.com.br)
- **Sugestões e Contato Geral**: [contato@mprogram.com.br](mailto:contato@mprogram.com.br)
- **Organização GitHub**: [MProgramCorp](https://github.com/MProgramCorp)

---

## Licença

Veja o arquivo [LICENSE.md](LICENSE.md) para os termos de uso do software.

## Notas de Lançamento

Veja o arquivo [RELEASES.md](RELEASES.md) para o histórico completo de versões e notas de lançamento do GernComp.

---

Agradecemos pelo seu apoio contínuo ao **GernComp**. Estamos comprometidos em oferecer a melhor experiência possível. Entre em contato conosco para sugestões ou feedback.
