# Gestão de Processos — Santa Isabel Despachante

Aplicação web (SPA) para gestão operacional de despachante automotivo, com sincronização em tempo real na nuvem via **Supabase** (PostgreSQL, Auth, Realtime e RPC) e contingência local via `localStorage`.

---

## 1. Estrutura de Arquivos

| Arquivo | Função |
| :--- | :--- |
| `index_2.html` | Aplicação completa (HTML5, CSS3 e JavaScript puro), sem etapa de build. |
| `supabase-config.js` | Configuração pública de conexão com o Supabase (`window.SUPABASE_CONFIG`). |

---

## 2. Configuração (`supabase-config.js`)

O arquivo `supabase-config.js` deve estar na mesma pasta que o arquivo HTML principal:

```javascript
window.SUPABASE_CONFIG = {
  url: 'https://SEU-PROJETO.supabase.co',
  anonKey: 'SUA-CHAVE-PUBLICA-ANON-OU-PUBLISHABLE',
  defaultEmail: '',
  syncPollIntervalMs: 30000
};
```

* **Validação de segurança:** a função `validateSupabaseConfig()` decodifica o payload JWT da chave configurada e bloqueia a execução caso detecte uma chave `service_role` exposta no frontend.
* **Biblioteca externa:** `@supabase/supabase-js@2` carregada via CDN.

---

## 3. Modelo de Dados (Supabase)

Todo o estado da aplicação é persistido de forma centralizada na tabela `app_state`, no registro `id = 'main'`, utilizando a coluna `state` (`JSONB`), `version` (`INTEGER`) e `updated_at` (`TIMESTAMPTZ`).

### Estrutura do objeto `state`

```json
{
  "processes": [],
  "vistorias": [],
  "history": [],
  "settings": {
    "stores": {
      "Captação": ["..."]
    },
    "serviceTypes": ["Transferência de propriedade", "..."],
    "commissionMin": 890
  },
  "meta": {
    "lastBackupAt": null,
    "changesSinceBackup": 0
  }
}
```

| Coleção | Campos Principais |
| :--- | :--- |
| `processes` | `id`, `receivedDate`, `plate`, `chassis`, `serviceType`, `owner`, `receiptDate`, `receiptDeadline`, `store`, `seller`, `amount`, `paymentType`, `reentry`, `commission`, `feeStatus`, `returnReason`, `observations`, `detranEntry`, `detranExit`, `fine`, `fineReason`, `docs`, `createdAt`, `updatedAt`. |
| `vistorias` | `id`, `category` (`problemas` \| `pendentes` \| `vendidos`), `plate`, `modelColor`, `store`, `date`, `seller`, `notes`, `createdAt`, `updatedAt`. |
| `history` | `id`, `at`, `user`, `action`, `plate`, `processId`, `details`. |
| `settings` | `stores` (mapa loja → lista de vendedores), `serviceTypes` (array) e `commissionMin` (número). |
| `meta` | `lastBackupAt` (ISO string ou `null`) e `changesSinceBackup` (contador para alerta de backup). |

---

## 4. Persistência, Realtime e Concorrência (`StorageRepo`)

Todas as operações de leitura e gravação passam pelo objeto `StorageRepo`:

* **Controle Otimista de Versão (`commit`):** envia o estado atualizado para a RPC `save_app_state(p_state, p_expected_version)`.
  * Se `p_expected_version` coincidir com a versão atual do servidor, o registro é atualizado e `version` é incrementada.
  * Se outro computador tiver gravado antes (`rpcRes.conflict === true`), a gravação é cancelada, o estado local é restaurado para o snapshot anterior e o modal de conflito é exibido.
* **Sincronização em Tempo Real:** escuta eventos `UPDATE` na tabela `app_state` (`id=eq.main`) via canal `app_state_live_sync`.
* **Fallback por Polling:** executa `checkVersionLightweight()` a cada `syncPollIntervalMs` (padrão: `30000` ms) e quando a aba volta a ficar visível (`visibilitychange`).
* **Cache Local:** mantém cópia de contingência em `localStorage` nas chaves `gestao_despachante_v1` e `gestao_despachante_v1_sync_meta`.

---

## 5. Regras de Negócio Principais

### 5.1 Cobrança e Comissão (`evaluatePaymentAndCommission`)
* Quando `paymentType === 'Obrigação'`:
  * Valor `>= 990`: ajusta automaticamente para `460.00` e marca `commission = 'Sim'`.
  * Valor `< 990`: ajusta automaticamente para `430.00` e marca `commission = 'Não'`.
* Nos demais tipos de cobrança (`Requisição`, `Isento/Sem cobrança`, `Pago direto`): compara `amount >= settings.commissionMin` (padrão `890`).

### 5.2 Normalização de Status (`normalizeProcessStatus`)
Mapeia variações textuais legadas (*Concluída*, *Finalizado*, *Devolvida*, *Rejeitado*) para os três status oficiais:
* `Em andamento`
* `Concluído`
* `Devolvido`

### 5.3 Prazos
* **Recibo (processos):** 30 dias corridos a partir de `receiptDate`. Alerta *Próximo do vencimento* nos últimos 7 dias.
* **Vistorias:** 30 dias corridos a partir de `date`. Alerta *Próximo do vencimento* nos últimos 15 dias.

---

## 6. Impressão e Exportação

* **CSV (Excel):** gerado com BOM UTF-8 (`\ufeff`) e delimitador `;`, com datas no padrão `DD/MM/AAAA` e valores decimais com vírgula.
* **PDF / Impressão Dinâmica (`applyPrintPageConfig`):** injeta dinamicamente uma tag `<style id="dynamicPrintPage">` no `<head>` antes de acionar `window.print()`:
  * **Aba Vistorias:** `@page { size: A4 portrait; margin: 1cm; }`
  * **Aba Relatórios:** `@page { size: A4 landscape; margin: 1cm; }`
* **Estilo `@media print`:** utiliza `line-height: 1.15`, oculta elementos `.no-print`, remove sombras/bordas dos painéis, expande tabelas para `100%`, repete `thead` entre páginas e preserva cores via `print-color-adjust: exact`.

---

## 7. Backup e Manutenção

* **Alerta automático de backup:** exibido quando há 3+ processos sem backup inicial, quando o último backup tem 7+ dias ou após 15+ alterações.
* **Limpeza da base (`clearDatabaseBtn`):** realiza automaticamente o download de `backup_antes_limpeza_AAAA-MM-DD.json` antes de limpar `processes`, `vistorias` e `history`, mantendo intactas as configurações em `settings`.