# Calculadora Trabalhista CLT (2026) — Rescisão & Hora Extra

Aplicação web para cálculo de **Rescisão de Contrato de Trabalho (TRCT)** e **Horas Extras** sob o regime da CLT (Brasil), desenvolvida em **HTML5, CSS3 e JavaScript puro**, em arquivo único e sem dependências externas. Todos os cálculos utilizam as tabelas oficiais de **INSS e IRRF vigentes em 2026**.

Link para usar: https://ferreiraecarlos.github.io/calculadora-rescisao-2026-2027/

## Funcionalidades

### 1. Calculadora de Rescisão CLT (TRCT)

* **Modalidades de rescisão:** Demissão sem justa causa, pedido de demissão, demissão por justa causa, acordo trabalhista (Art. 484-A da CLT) e término de contrato por prazo determinado/experiência.
* **Aviso prévio proporcional (Lei nº 12.506/2011):** Cálculo automático de 30 dias + 3 dias por ano completo (limite de 90 dias), com projeção para 13º salário e férias proporcionais.
* **13º salário por exercício:** Separação automática de avos, INSS e IRRF por ano civil quando a projeção do aviso prévio indenizado cruza a virada do ano.
* **Saldo de salário no padrão TRCT:** Cálculo baseado no mês comercial de 30 dias.
* **FGTS e Multa Rescisória:** Painel dedicado com cálculo de 8% sobre as verbas rescisórias, multa de 40% (sem justa causa) ou 20% (acordo), e regra correta de saque no acordo (`80%` do saldo + `100%` da multa).

### 2. Calculadora de Hora Extra

* **Jornada configurável:** Divisores padrão (`220h`, `200h`, `180h`, `150h`) ou divisor personalizado, além de campo opcional para adicionais fixos na base (periculosidade/insalubridade).
* **Horas extras diurnas e noturnas:** Entradas em horas e minutos para **HE 50%** (dias úteis/sábados), **HE 100%** (domingos/feriados), **HE Noturna 50%** e **HE Noturna 100%**.
* **Regras de trabalho noturno:** Integração do adicional noturno na base da hora extra noturna (OJ 97 SDI-1 TST) e opção de **hora noturna reduzida de 52m30s** (Art. 73, §1º da CLT).
* **Reflexo no DSR:** Cálculo opcional do Descanso Semanal Remunerado sobre horas extras (`domingos e feriados ÷ dias úteis`).
* **Impacto tributário marginal no holerite:** Estimativa de Δ INSS, Δ IRRF (tabelas 2026), FGTS adicional (8%) e valor líquido adicional estimado.

### 3. Tributação Oficial 2026 & Usabilidade

* **INSS progressivo 2026:** Calculado separadamente para saldo de salário e 13º salário na rescisão, e pela diferença marginal na folha de horas extras.
* **IRRF 2026:** Comparação automática entre deduções legais e desconto simplificado (`R$ 607,20`), aplicando isenção total para rendimentos brutos até `R$ 5.000,00` e redução gradual até `R$ 7.350,00`.
* **Interface e Acessibilidade:**
  * Navegação por abas (`Rescisão CLT` / `Hora Extra`) com atributos ARIA (`tablist`, `tab`, `tabpanel`, `aria-invalid`, `aria-describedby`, `aria-live="polite"`).
  * Layout responsivo em duas colunas no desktop e empilhado no mobile.
  * Alternância de **Modo Claro / Escuro** com detecção do sistema e persistência segura em `localStorage`.
  * Impressão limpa / exportação em PDF (`@media print`) adaptada à aba ativa e cópia rápida do resumo para a área de transferência.

## Base Legal Utilizada

* **CLT** — Consolidação das Leis do Trabalho (Decreto-Lei nº 5.452/1943), Art. 484-A (Acordo Trabalhista) e Art. 73, §1º (Hora Noturna Reduzida).
* **Lei nº 12.506/2011** — Aviso prévio proporcional ao tempo de serviço.
* **Lei nº 605/1949 & Súmula 172 do TST** — Reflexo das horas extras no Descanso Semanal Remunerado (DSR).
* **OJ 97 da SDI-1 do TST** — Integração do adicional noturno na base de cálculo da hora extra noturna.
* **Portaria Interministerial MPS/MF nº 13/2026** — Faixas progressivas e teto do INSS 2026.
* **Lei nº 15.270/2025** — Tabela do IRRF, isenção até R$ 5.000,00 e redução gradual em 2026.

## Como Usar

### Localmente

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno.

### Publicando no GitHub Pages

1. Renomeie o arquivo principal da calculadora para `index.html` na raiz do repositório.
2. No GitHub, acesse **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.
4. Salve e aguarde alguns instantes para acessar o link público do projeto.

## Roadmap (Próximas Melhorias)

* [ ] Opção para cálculo de férias vencidas em dobro (Art. 137 da CLT).
* [ ] Detecção automática de novo período aquisitivo vencido quando a projeção do aviso prévio ultrapassa o aniversário de admissão.
* [ ] Suporte opcional a médias de verbas variáveis na rescisão (horas extras, comissões, adicional noturno, insalubridade e periculosidade).
* [ ] Adição de testes automatizados para o motor de cálculo.

## Aviso Legal

Os valores exibidos por esta calculadora são **estimativas** para fins informativos e de conferência inicial. Convenções coletivas de trabalho, médias salariais variáveis, faltas injustificadas, descontos específicos e entendimentos sindicais podem alterar o valor final homologado.

## Licença

Este projeto está licenciado sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
