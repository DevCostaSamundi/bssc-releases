<div align="center">

# 🧬 BSSC — Instaladores

**Sistema de Gestão Biométrica para controlo de assiduidade.**

[![Última versão](https://img.shields.io/github/v/release/DevCostaSamundi/bssc-releases?label=%C3%BAltima%20vers%C3%A3o&color=2ea44f)](https://github.com/DevCostaSamundi/bssc-releases/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
![Arquitetura](https://img.shields.io/badge/arquitetura-64%20bits-6e7681)

## [⬇️ Descarregar a versão mais recente](https://github.com/DevCostaSamundi/bssc-releases/releases/latest)

</div>

---

## 📌 O que é o BSSC

O **BSSC** é uma aplicação para Windows que gere a assiduidade a partir de dispositivos biométricos ZKTeco: recolhe as picagens, sincroniza os utilizadores com os terminais e calcula horários, escalas, horas extras, faltas e ausências.

## ✨ Funcionalidades

- 👥 Gestão de utilizadores e dispositivos biométricos
- 🕘 Recolha automática das picagens
- 🧮 Escalas, horas extras, faltas, ausências e justificativas
- 📊 Relatórios com exportação para PDF, Word e Excel
- 💾 Backup manual e agendado
- 🔄 Atualizações automáticas, com a sua confirmação

## 💻 Requisitos

- Windows **10 ou 11**, 64 bits
- Permissões de **administrador** para instalar
- Ligação à internet para descarregar o instalador e receber atualizações
- Dispositivos ZKTeco compatíveis, acessíveis na rede

## 🛠️ Instalação passo a passo

### 1. Antes de instalar
- Feche o BSSC.
- Faça uma **cópia de segurança dos dados**: no Explorador de Ficheiros escreva `%APPDATA%` na barra de endereços, prima Enter e copie a pasta **BSSC** para outro local (pen drive, outro disco ou Secretária).

### 2. Desinstalar a versão anterior (se existir)
*Definições do Windows → Aplicações → Aplicações instaladas → BSSC → Desinstalar.*

### 3. Descarregar o instalador
Abra a [página da versão mais recente](https://github.com/DevCostaSamundi/bssc-releases/releases/latest) e, em **Assets**, descarregue **apenas** o ficheiro `BSSC-Setup-….exe`.

> Os restantes ficheiros (`.blockmap`, `latest.yml` e *Source code*) **não** são necessários.

### 4. Instalar
1. Faça duplo clique no ficheiro descarregado.
2. Se aparecer **"O Windows protegeu o seu PC"**, é normal: a aplicação ainda não tem assinatura digital. Clique em **Mais informações → Executar mesmo assim**.
3. Quando for pedida permissão de administrador, clique em **Sim**.
4. Mantenha as opções sugeridas e conclua a instalação. **Não desligue o computador** durante o processo.

### 5. Primeira abertura
Na primeira abertura o BSSC pode demorar alguns minutos a iniciar e mostra o ecrã **"BSSC a iniciar"**. Aguarde e **não feche** a aplicação.

### 6. Confirmar (opcional, para a equipa de TI)
Abra os **Serviços** do Windows (`services.msc`) e confirme que **BSSC Logs Collector** e **BSSC Users Sync** estão *Em execução*.

## 🔄 Atualizações automáticas

Não é preciso desinstalar nem reinstalar para receber versões novas.

1. Quando existir uma versão nova, o BSSC mostra **"Atualização disponível"**.
2. Clique em **Atualizar agora** e aguarde o download.
3. Clique em **Reiniciar e atualizar**. A aplicação fecha e volta a abrir sozinha.

Pode escolher **Mais tarde**, mas recomendamos atualizar assim que possível. Não desligue o computador durante a atualização.

## 💾 Os meus dados e backups

| O quê | Onde |
|---|---|
| Dados da aplicação | `%APPDATA%\BSSC` |
| Backups | `Documentos\Backup_System_Bssc` (a pasta Documentos pode estar no OneDrive) |
| Registos para suporte | `%APPDATA%\BSSC\logs\electron.log` |

Faça sempre uma cópia da pasta de dados antes de desinstalar.

## 🗑️ Desinstalar

*Definições do Windows → Aplicações → Aplicações instaladas → BSSC → Desinstalar.*

## 🩺 Problemas frequentes

| Problema | O que fazer |
|---|---|
| "O Windows protegeu o seu PC" | É normal. Clique em *Mais informações* e depois em *Executar mesmo assim*. |
| O antivírus bloqueou ou apagou ficheiros | Não continue a instalação e contacte o suporte. |
| "O servidor interno não arrancou" | Não repita a instalação. Contacte o suporte e envie o ficheiro `electron.log`. |
| A primeira abertura é lenta | É normal. Aguarde alguns minutos com o ecrã "BSSC a iniciar". |
| Não aparece a atualização | É necessária ligação à internet. A verificação acontece cerca de 20 segundos depois de abrir a aplicação e de 6 em 6 horas. Feche e volte a abrir o BSSC para forçar uma nova verificação. |

## 📞 Suporte

Em caso de problema, contacte-nos e indique:

- o que estava a fazer quando o problema surgiu;
- uma captura de ecrã (ou fotografia) da mensagem, se existir;
- a hora aproximada do problema;
- o ficheiro `electron.log` (em `%APPDATA%\BSSC\logs`).

📧 **[email de suporte[devcostasamundi@gmail.com]]** · 📱 **[telefone / WhatsApp[937181519]]**

## ℹ️ Notas

- Este repositório contém **apenas os instaladores**. O código-fonte é privado.
- Em cada versão o GitHub mostra também *Source code (zip)* e *(tar.gz)*. Não são necessários: descarregue só o `.exe`.

---

<div align="center">

© 2026 Costa Mande Samundi · Todos os direitos reservados

</div>
