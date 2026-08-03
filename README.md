# Plugin — Sócio de Gestão

O maestro do escritório digital. Organiza rotina e prazos, mantém o pipeline de casos e
leads e **orquestra os 5 sócios** da Sociedade Digital. Funciona em modo básico sozinho e
desbloqueia o modo automático quando você conecta suas ferramentas.

## O que vem no plugin
- **Skill `socio-de-gestao`** — o cérebro do maestro.
- **Comando `/plano-operacao`** — gera o Plano de Operação do Escritório.

## Como instalar
1. No Claude, vá em **Personalizar → (＋) → Instalar plugin** e envie este pacote (.zip).
2. Ative o plugin na lista.

## Conexões (modo automático — requer plano pago)
O plugin **não** carrega suas conexões: você autoriza cada uma com o seu login, uma vez.
- **ClickUp** — pipeline de casos/leads.
- **Google (Gmail + Agenda)** — follow-ups e prazos/compromissos.
- **Monitor de prazos (plugin DJen)** — monitoramento de publicações pela sua OAB.

Em **Configurações → Conectores**, conecte ClickUp e Google; instale também o plugin de
monitoramento de prazos. Sem essas conexões, o Sócio de Gestão funciona no modo básico
(organiza e você alimenta) e avisa o que falta conectar.

> Importante: nenhum plugin faz login pelas suas contas. A autorização (OAuth) é sempre
> sua, e os recursos conectados exigem um plano pago do Claude.
