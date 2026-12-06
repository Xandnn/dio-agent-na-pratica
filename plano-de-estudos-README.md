# Plano de Estudos — DevOps, SRE Jr & Infraestrutura

Guia de evolução técnica estruturado a partir da minha base atual (Estágio em Infraestrutura de TI, Engenharia da Computação e Formação Linux Fundamentals concluída), com foco em **Linux, CI/CD, Containers/Orquestração e Observabilidade (Prometheus & Grafana)**.

- **Plataforma principal:** [DIO (Plano PRO Global)](https://www.dio.me)
- **Ritmo estimado:** ~7h/semana (1h seg–sex + 2h sáb) · **Duração prevista:** 8 semanas
- **Paralelo recomendado:** **English4Tech (DIO Global)** — 15 a 20 min/dia para vocabulário técnico de infraestrutura e entrevistas.

---

## Trilha Base na DIO (Módulos Reais)

### 1. Formação DevOps Fundamentals *(duração estimada por módulos)*
- [ ] Módulo 1: Bem-Vindo à Sua Jornada de DevOps
- [ ] Módulo 2: Os Seus Primeiros Passos em DevOps
- [ ] Módulo 3: Aplicando DevOps na Prática *(automação e CI/CD com GitLab)*
- [ ] Módulo 4: Fundamentos de Cloud Computing e Azure DevOps

### 2. Formação CI/CD com GitLab *(duração estimada por módulos)*
- [ ] Módulo 1: Primeiros Passos com o GitLab
- [ ] Módulo 2: Conceitos e Arquitetura do GitLab
- [ ] Módulo 3: Criando Pipelines: Do Desenvolvimento à Produção com GitLab

### 3. Formação Docker Fundamentals *(15h)*
- [ ] Módulo 1: Introdução ao Docker *(5 atividades)*
- [ ] Módulo 2: Docker File e Docker Compose *(4 atividades)*
- [ ] Módulo 3: Trabalhando com Cluster e Docker Swarm *(5 atividades)*

### 4. Formação Kubernetes Fundamentals *(19h)*
- [ ] Módulo 1: Introdução ao Kubernetes *(4 atividades)*
- [ ] Módulo 2: Primeiros Passos com o Kubernetes *(3 atividades)*
- [ ] Módulo 3: Expondo e Conectando Aplicações Kubernetes *(4 atividades)*
- [ ] Módulo 4: Automatizando Deployments com Kubernetes *(5 atividades — inclui Pipeline de Deploy com GitLab e Kubernetes)*

---

## Cronograma Semanal e Marcos de Portfólio

| Semana | Foco na DIO | Entrega prática (GitHub / LinkedIn) |
|---|---|---|
| **Semana 1** | **DevOps Fundamentals** — Módulos 1, 2 e início do 3 | Fixar (**Pin**) os repositórios principais no GitHub; atualizar descrições das experiências no LinkedIn com entregas concretas. |
| **Semana 2** | **DevOps Fundamentals** — Fim do Módulo 3 e Módulo 4 + **CI/CD com GitLab** (Módulo 1) | Adicionar prints reais do **Grafana** e dos endpoints no `README.md` do `Projeto-korp-network`. |
| **Semana 3** | **CI/CD com GitLab** — Módulos 2 e 3 | Criar workflow de CI (GitHub Actions ou GitLab CI) no `Projeto-korp-network` validando build/testes em Go e `docker compose config`, com commits granulares. |
| **Semana 4** | **Docker Fundamentals** — Módulos 1 e 2 | Revisar Dockerfile/multi-stage e Compose do `Projeto-korp-network`; documentar decisões técnicas e evidências de execução no `devops-lab-aws`. |
| **Semana 5** | **Docker Fundamentals** — Módulo 3 (Docker Swarm + Vagrant) | Comparar e documentar aprendizados de Swarm (`Linux-microsservi-os`) vs. Compose/K3s no portfólio; publicar 1 post técnico no LinkedIn mostrando o painel do Grafana no ar. |
| **Semana 6** | **Kubernetes Fundamentals** — Módulos 1 e 2 | Adicionar validações automáticas de IaC (`terraform fmt -check`, `terraform validate`) no pipeline do `devops-lab-aws`. |
| **Semana 7** | **Kubernetes Fundamentals** — Módulo 3 + início do Módulo 4 | Consolidar manifestos e evidências do K3s (`kubectl get pods`, Services e Ingress/NodePort) no `devops-lab-aws`. |
| **Semana 8** | **Kubernetes Fundamentals** — Fim do Módulo 4 (Pipeline de Deploy GitLab + K8s) | Publicar o projeto final de pipeline de deploy no GitHub com `README.md` completo, prints e diagrama; preparar roteiro de apresentação dos 2–3 melhores projetos para entrevistas. |

---

## Marcos de Progresso (Checkpoints)

- **Fim da Semana 2:** Vitrine do GitHub e LinkedIn alinhadas para Analista/DevOps/SRE Jr + evidências do Grafana no ar.
- **Fim da Semana 3:** Primeiro projeto com esteira de CI automatizada rodando a cada commit.
- **Fim da Semana 5:** Domínio consolidado de containers e entrega de conteúdo técnico próprio no LinkedIn.
- **Fim da Semana 8:** Portfólio com fluxo completo (código, container, observabilidade, IaC e pipeline de deploy em Kubernetes).

---

## Próxima Etapa Após as 8 Semanas

- [ ] Aprofundar em Cloud com as Formações de **AWS** na DIO (conectando com `devops-lab-aws`) e buscar **Bootcamps** abertos de Cloud/DevOps/SRE em [dio.me](https://www.dio.me) para novos Desafios de Projeto.

## Referências Oficiais de Apoio

- [Plataforma DIO](https://www.dio.me)
- [Documentação Docker](https://docs.docker.com/)
- [Documentação Kubernetes](https://kubernetes.io/docs/)
- [Documentação GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [Documentação Prometheus](https://prometheus.io/docs/) e [Documentação Grafana](https://grafana.com/docs/)
- [Documentação Terraform](https://developer.hashicorp.com/terraform/docs)
