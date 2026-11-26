# Suíte de Mini Simuladores de Redes Locais (REA)

**Meio Compartilhado (Hub vs. Switch) e Resolução de Endereçamento (Protocolo ARP)**

Recurso Educacional Digital (RED) disponibilizado como **Recurso Educacional Aberto (REA)**, desenvolvido na disciplina **Tópicos Especiais em Computação (TEEC) — Unidade III: Tecnologias Educacionais**, do Programa de Pós-Graduação em Ciência da Computação (**PPGCOMP / ICEN**) da **Universidade Federal do Pará (UFPA)**.

- **Autor:** Rogério Rodrigues Melo
- **Docente Responsável:** Profª Drª Yomara Pinheiro Pires
- **Acesso Online (GitHub Pages):** https://roogermello.github.io/redes-locais-simuladores-rea/

---

## Módulos da Suíte

| Módulo | Arquivo | Conceitos de Redes Trabalhados | Acesso Direto |
| :--- | :--- | :--- | :--- |
| **Módulo 1 — Túnel CSMA/CD: Do Hub ao Switch** | `Jogo01-Tunel.html` | Meio compartilhado, *Carrier Sense*, colisão física, *Jam Signal*, *Backoff* exponencial, domínios de colisão e comutação *Full-Duplex*. | [Abrir Jogo 01](https://roogermello.github.io/redes-locais-simuladores-rea/Jogo01-Tunel.html) |
| **Módulo 2 — Condomínio ARP: Missão IP → MAC** | `Jogo02-EntregadorARP.html` | Endereço lógico (IP) vs. endereço físico (MAC), *ARP Request* em *Broadcast* (`FF:FF`), *ARP Reply* em *Unicast* e eficiência do *Cache ARP*. | [Abrir Jogo 02](https://roogermello.github.io/redes-locais-simuladores-rea/Jogo02-EntregadorARP.html) |

---

## Como Jogar e Controles

### Módulo 1: Túnel CSMA/CD (`Jogo01-Tunel.html`)
Entregue **8 pacotes** do **Host A** ao **Host B**:
- **Movimentação:** `Setas` ou `W A S D` (ou direcional tátil em telas *touch*).
- **Escutar o Meio (*Carrier Sense*):** aproxime-se da porta do túnel e segure `E` para ouvir o ruído da linha e aguardar o semáforo acender em **VERDE (Canal Livre)**.
- **Janela de Travessia no Hub:** atravesse rapidamente (~5 s) para evitar colisões com outros hosts; em caso de colisão, ocorre envio de *Jam Signal* e espera obrigatória em *Backoff* exponencial (`1.5s → 3.0s → 5.0s`).
- **Upgrade para Switch:** após vivenciar entregas e colisões no Hub, pressione `U` (ou clique em **Mudar para Switch**) para abrir 4 pistas *Full-Duplex* isoladas e comparar o desempenho final.

### Módulo 2: Condomínio ARP (`Jogo02-EntregadorARP.html`)
Entregue **10 encomendas** (com IPs repetidos para exercitar o *Cache ARP*) retiradas na Portaria para 5 portas identificadas apenas pelo endereço **MAC**:
- **Movimentação:** `Setas` ou `W A S D` (ou direcional tátil em dispositivos móveis).
- **Pegar / Entregar Encomenda:** `Espaço` ou `B` diante da Portaria ou da porta de destino (ou botão **Pegar / Entregar** na tela).
- **Disparar Broadcast ARP (*ARP Request*):** vá ao Saguão Central e pressione `G` (ou `Espaço`) para acionar a buzina de *Broadcast* (`FF:FF`) quando houver *Cache Miss*.
- **Cache Hit (Entrega Silenciosa):** quando o IP já estiver gravado na **Tabela ARP**, a linha correspondente pisca em verde e a porta de destino acende no mapa — siga diretamente até ela sem buzinar.

---

## Arquitetura Técnica e Uso Offline (Offline-First)

- **Zero dependências externas:** desenvolvidos em **HTML5, CSS3, JavaScript puro (Canvas 2D)** e áudio sintetizado nativamente via **Web Audio API**.
- **Uso em laboratórios sem internet:** baixe este repositório (**Code → Download ZIP**), extraia os arquivos e abra `index.html` (ou qualquer um dos simuladores `.html`) diretamente no navegador via protocolo `file://`.
- **Reuso e Remix (5Rs):** o código-fonte não é minificado e está estruturado em arquivos únicos autocontidos, facilitando a leitura, tradução e adaptação por outros docentes.

---

## Licença Aberta (REA)

**Suíte de Mini Simuladores de Redes Locais** © 2026 por **Rogério Rodrigues Melo** (TEEC / PPGCOMP / UFPA) está licenciado sob a licença **[Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br)**.

Você tem liberdade para **reter, reutilizar, revisar, remixar e redistribuir** este material para fins educacionais, desde que atribua o devido crédito ao autor original e compartilhe eventuais adaptações sob a mesma licença.
