# PulseFit

App fitness PWA (musculação, esportes, GPS tipo Strava, nutrição, evolução). Publicação: GitHub Pages em `https://vaz-gabriel.github.io/PulseFit-app/`.

## Publicar (GitHub Pages)
1. Envie TODOS os arquivos desta pasta (exceto `backup-original/`, opcional) para a raiz do repositório `Vaz-Gabriel/PulseFit-app`.
2. Settings → Pages → Branch `main` / pasta `/ (root)`.
3. Abra a URL com HTTPS. GPS, PWA e Bluetooth só funcionam em HTTPS.
4. Atualizações: ao publicar, o Service Worker (rede primeiro) entrega a versão nova sozinho. Para forçar, aumente `V` em `sw.js`.

## Instalar no celular
- Android: Chrome → menu ⋮ → Instalar aplicativo.
- iPhone: Safari → Compartilhar → Adicionar à Tela de Início.

## O que está implementado e funciona
- App original preservado: menu lateral/inferior e ícones SVG, treinos, esportes, nutrição (macros, receitas, hidratação), evolução, ficha, conquistas, modo Personal, login local, tema claro/escuro.
- **GPS (aba Esportes):** corrida, caminhada e bike; distância por Haversine; tempo, ritmo médio/atual, velocidade média/atual, calorias estimadas; pausar/retomar/finalizar; trajeto desenhado; salva no histórico; exporta **GPX**.
- Filtros: descarta precisão pior que 25 m, saltos acima da velocidade possível da modalidade e jitter parado (<3 m). Ao pausar, o trecho até a retomada não é somado.
- Mensagens para permissão negada e perda de sinal. Tela mantida ligada via Wake Lock (quando o navegador suporta).
- **watch.html (modo relógio):** botões grandes, GPS, cronômetro, distância, ritmo, velocidade e frequência cardíaca por Web Bluetooth. Salva a sessão e o app a importa ao abrir.
- Backup: exportar/importar JSON. PWA: manifest corrigido, SW com versão e sem risco de ficar preso em versão antiga.

## Limites (leia)
- **GPS com tela bloqueada:** NÃO funciona de forma garantida em PWA (iOS suspende a página; Android pode suspender). Só um app nativo faz rastreio em segundo plano.
- **Smartwatch:** PWA não instala em Apple Watch (exige watchOS/Swift) nem em Galaxy Watch (exige Wear OS/Kotlin). `watch.html` roda apenas em relógios com navegador, e em qualquer celular.
- **FC por Bluetooth:** só sensores que anunciam o serviço padrão Heart Rate; Chrome/Edge (Android, desktop). Safari/iOS não suporta Web Bluetooth.
- **Relógios genéricos (Da Fit, FitPro, GloryFit, WearFit, HryFine):** não há API pública oficial verificada; sincronização automática NÃO existe aqui.
- **Sem nuvem/multiusuário real:** login e dados ficam no aparelho (localStorage, senha só ofuscada em base64: não use senhas reais). Supabase/RLS não foi implementado.
- A foto do prato e a busca por IA só funcionam no ambiente Claude (`window.claude`); fora dele, o app avisa e o registro é manual.
- Mapa com tiles reais não incluído (evita dependência externa): o trajeto é desenhado em SVG.

## Próximos passos (arquitetura)
Android: Kotlin + Health Connect/Health Services + Foreground Service de localização. Apple Watch: SwiftUI + HealthKit/WorkoutKit. Nuvem: Supabase (Auth + tabelas por `user_id` com RLS). Nada disso foi construído.
