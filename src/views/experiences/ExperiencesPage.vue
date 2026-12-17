<template>
    <v-container class="pa-5">
        <v-row v-for="(experience, n) in experiences" :key="n">
            <v-col cols="12">
                <v-row align="center" class="ml-2">
                    <v-col cols="auto">
                        <v-avatar size="70">
                            <v-img :src="experience.image" contain></v-img>
                        </v-avatar>
                    </v-col>
                    <v-col>
                        <span class="text-h5">{{ experience.company }}</span>
                    </v-col>
                </v-row>
            </v-col>
            <v-col cols="12">
                <v-timeline align-top dense>
                    <v-timeline-item v-for="(item, i) in experience.timeline" :key="i" small fill-dot color="#52796f">
                        <v-card class="elevation-2">
                            <v-card-title>{{ item.position }}</v-card-title>
                            <v-card-subtitle>{{ item.period }}</v-card-subtitle>
                            <v-card-text>
                                <v-row>
                                    <v-col cols="12">
                                        <p>
                                            <span class="black--text" v-html="item.description" />
                                        </p>
                                    </v-col>
                                </v-row>
                                <v-row no-gutters class="mt-2">
                                    <v-col cols="12" sm="6">
                                        <v-row no-gutters>
                                            <v-col cols="12">
                                                <b>Principais Soft Skills</b>
                                            </v-col>
                                            <v-col v-for="(skill, k) in item.softskills" cols="auto" class="pa-1"
                                                :key="k">
                                                <v-chip color="#52796f" small class="white--text">
                                                    <v-icon left small>{{ skill.icon }}</v-icon>
                                                    <span>{{ skill.title }}</span>
                                                </v-chip>
                                            </v-col>
                                        </v-row>
                                    </v-col>
                                    <v-col cols="12" sm="6">
                                        <v-row no-gutters>
                                            <v-col cols="12">
                                                <b>Principais Hard Skills</b>
                                            </v-col>
                                            <v-col v-for="(skill, k) in item.hardskills" cols="auto" class="pa-1"
                                                :key="k">
                                                <v-chip color="#2B2D42" small class="white--text">
                                                    <v-icon left small>{{ skill.icon }}</v-icon>
                                                    <span>{{ skill.title }}</span>
                                                </v-chip>
                                            </v-col>
                                        </v-row>
                                    </v-col>
                                </v-row>
                            </v-card-text>
                        </v-card>
                    </v-timeline-item>
                </v-timeline>
            </v-col>
        </v-row>
    </v-container>
</template>

<script>
export default {
    data() {
        return {
            experiences: [
            {
                    company: "Agrotis Agroinformatica",
                    image: require("../../assets/experiences/logo_agrotis.png"),
                    timeline: [
                        {
                            "position": "Tech Leader do time de IA",
                            "period": "Fevereiro de 2026 até o momento",
                            "description": "Atuo como Tech Leader do time de Inteligência Artificial da Agrotis, após passar pelo projeto Produtor Rural como referência técnica das plataformas Web. Hoje lidero a construção e a arquitetura de soluções de IA, com agentes conversacionais, IA preditiva e ecossistemas agênticos, conectando os modelos à engenharia de software em produção, em um ecossistema que envolve Java, React e microsserviços com Kafka. Também acompanho de perto todo o fluxo de entrega, utilizando Jenkins e Kubernetes para garantir deploys seguros em produção. No dia a dia, conduzo cerimônias ágeis e participo ativamente da mentoria técnica do time, sempre alinhando as decisões técnicas com os objetivos do produto.",
                            "softskills": [
                                {
                                    "icon": "mdi-account-group",
                                    "title": "Liderança Tecnica de Equipes"
                                },
                                {
                                    "icon": "mdi-brain",
                                    "title": "Pensamento Crítico"
                                },
                                {
                                    "icon": "mdi-sprout",
                                    "title": "Mentoria e Desenvolvimento de Pessoas"
                                },
                                {
                                    "icon": "mdi-gesture-tap-button",
                                    "title": "Tomada de Decisão"
                                },
                                {
                                    "icon": "mdi-lightbulb-on-outline",
                                    "title": "Fomento à Inovação"
                                },
                            ],
                            "hardskills": [
                                {
                                    "icon": "mdi-robot-outline",
                                    "title": "Agentes Conversacionais e Ecossistemas Agênticos"
                                },
                                {
                                    "icon": "mdi-chart-line",
                                    "title": "IA Preditiva"
                                },
                                {
                                    "icon": "mdi-language-java",
                                    "title": "Java"
                                },
                                {
                                    "icon": "mdi-react",
                                    "title": "React"
                                },
                                {
                                    "icon": "mdi-kubernetes",
                                    "title": "Kubernetes"
                                },
                                {
                                    "icon": "mdi-view-column",
                                    "title": "Scrum e Kanban"
                                },
                                {
                                    "icon": "mdi-lan",
                                    "title": "Arquitetura de Sistemas Distribuídos e Microserviços"
                                }
                            ]
                        }
                    ]
                },
                {
                    company: "Amelsy",
                    image: "https://amelsy.com.br/logo.png",
                    timeline: [
                        {
                            "position": "Fundador",
                            "period": "Atual (amelsy.com.br)",
                            "description": "Sou fundador da Amelsy, plataforma completa de gestão para psicólogos, nutricionistas e profissionais da saúde, com agenda inteligente sincronizada ao Google Calendar, prontuários eletrônicos, controle financeiro e aplicativo para pacientes. A plataforma conta com a AmelIA, copiloto de Inteligência Artificial que responde em linguagem natural sobre pacientes, sessões e finanças, sugere encaixes de agenda e apoia reagendamentos pelo WhatsApp, com isolamento e privacidade de dados e conformidade com a LGPD.",
                            "softskills": [
                                {
                                    "icon": "mdi-lightbulb-on-outline",
                                    "title": "Empreendedorismo e Visão de Produto"
                                },
                                {
                                    "icon": "mdi-bullseye-arrow",
                                    "title": "Orientação para Resultados"
                                },
                                {
                                    "icon": "mdi-handshake",
                                    "title": "Foco no Cliente"
                                }
                            ],
                            "hardskills": [
                                {
                                    "icon": "mdi-robot-outline",
                                    "title": "Copiloto de IA (AmelIA)"
                                },
                                {
                                    "icon": "mdi-cloud-outline",
                                    "title": "Produto SaaS"
                                },
                                {
                                    "icon": "mdi-shield-lock-outline",
                                    "title": "LGPD e Privacidade de Dados"
                                },
                                {
                                    "icon": "mdi-calendar-sync",
                                    "title": "Integrações (Google Calendar e WhatsApp)"
                                }
                            ]
                        }
                    ]
                },
                {
                    company: "PG Mais Soluções em Tecnologia da Informação",
                    image: require("../../assets/experiences/logo_pg_nova.svg"),
                    timeline: [
                        {
                            "position": "Coordinator Development",
                            "period": "Janeiro de 2025 até Fevereiro de 2026",
                            "description": "Atuei como coordenador de seis times de desenvolvimento na PGMais, abrangendo áreas como mensageria, inteligência artificial, automação e produtos digitais. Lidero iniciativas de inovação, organização técnica e gestão de pessoas, com foco em eficiência operacional, entrega de valor e desenvolvimento contínuo das equipes. Implantei modelos como Dual-Track Agile e conduzo ações estratégicas com acompanhamento de KPIs, DRE e capacidade técnica dos times.",
                            "softskills": [
                                {
                                    "icon": "mdi-account-group",
                                    "title": "Liderança Estratégica de Equipes"
                                },
                                {
                                    "icon": "mdi-brain",
                                    "title": "Pensamento Estratégico"
                                },
                                {
                                    "icon": "mdi-chart-box-outline",
                                    "title": "Gestão de Resultados e Indicadores"
                                },
                                {
                                    "icon": "mdi-sprout",
                                    "title": "Mentoria e Desenvolvimento de Pessoas"
                                },
                                {
                                    "icon": "mdi-gesture-tap-button",
                                    "title": "Tomada de Decisão"
                                },
                                {
                                    "icon": "mdi-lightbulb-on-outline",
                                    "title": "Fomento à Inovação"
                                }
                            ],
                            "hardskills": [
                                {
                                    "icon": "mdi-robot-outline",
                                    "title": "IA Generativa e Preditiva"
                                },
                                {
                                    "icon": "mdi-docker",
                                    "title": "Docker e Kubernetes"
                                },
                                {
                                    "icon": "mdi-language-php",
                                    "title": "PHP (Laravel, Zend)"
                                },
                                {
                                    "icon": "mdi-vuejs",
                                    "title": "VueJS e ReactJS"
                                },
                                {
                                    "icon": "mdi-view-column",
                                    "title": "Scrum e Kanban"
                                },
                                {
                                    "icon": "mdi-finance",
                                    "title": "Gestão de DRE e Capacity"
                                },
                                {
                                    "icon": "mdi-monitor-dashboard",
                                    "title": "Acompanhamento de KPIs"
                                },
                                {
                                    "icon": "mdi-lan",
                                    "title": "Arquitetura de Sistemas Distribuídos"
                                }
                            ]
                        }
                        ,
                        {
                            "position": "Squad Leader (Inteligência Artificial)",
                            "period": "Março de 2024 à Janeiro de 2025",
                            "description": "Liderei o time de Inteligência Artificial da PGMais, conduzindo projetos de IA conversacional (Watson), IA preditiva e automação inteligente. Fui responsável pela gestão técnica e operacional da squad, conduzindo cerimônias ágeis, acompanhando indicadores (KPIs e DRE), organizando backlog e capacitando o time. Atuei de forma próxima à liderança da empresa com entregas estratégicas e relatórios executivos.",
                            "softskills": [
                                {
                                    "icon": "mdi-account-group",
                                    "title": "Liderança de Equipe"
                                },
                                {
                                    "icon": "mdi-sprout",
                                    "title": "Mentoria e Desenvolvimento de Pessoas"
                                },
                                {
                                    "icon": "mdi-chart-box-outline",
                                    "title": "Gestão de KPIs e DRE"
                                },
                                {
                                    "icon": "mdi-brain",
                                    "title": "Pensamento Estratégico"
                                },
                                {
                                    "icon": "mdi-comment-processing",
                                    "title": "Comunicação Eficaz"
                                },
                                {
                                    "icon": "mdi-bug-check",
                                    "title": "Resolução de Problemas"
                                }
                            ],
                            "hardskills": [
                                {
                                    "icon": "mdi-robot-outline",
                                    "title": "IA Conversacional (Watson)"
                                },
                                {
                                    "icon": "mdi-language-java",
                                    "title": "Java (Spring)"
                                },
                                {
                                    "icon": "mdi-react",
                                    "title": "ReactJS"
                                },
                                {
                                    "icon": "mdi-docker",
                                    "title": "Docker"
                                },
                                {
                                    "icon": "mdi-kubernetes",
                                    "title": "Kubernetes"
                                },
                                {
                                    "icon": "mdi-view-column",
                                    "title": "Kanban"
                                },
                                {
                                    "icon": "mdi-restore",
                                    "title": "Scrum"
                                },
                                {
                                    "icon": "mdi-atom",
                                    "title": "Arquitetura de Sistemas Inteligentes"
                                }
                            ]
                        }
                        ,
                        {
                            position: "Squad Leader (Front-end)",
                            period: "Novembro de 2023 à Março de 2024",
                            description: "Gerenciei um time de desenvolvimento front-end, implementando soluções com VueJS e outras tecnologias web. Conduzi cerimônias Scrum, garantindo entregas de alta qualidade e promovendo o desenvolvimento profissional da equipe. Fui responsável por definir padrões de design e boas práticas, gerenciar o backlog e acompanhar a performance do time, sempre em busca de otimização e inovação.",
                            softskills: [
                                {
                                    icon: "mdi-account-group",
                                    title: "Gestão de Performance da Equipe"
                                },
                                {
                                    icon: "mdi-comment-quote",
                                    title: "Feedback Constante"
                                },
                                {
                                    icon: "mdi-comment-processing",
                                    title: "Comunicação Eficaz"
                                },
                                {
                                    icon: "mdi-bullseye-arrow",
                                    title: "Orientação para Resultados"
                                },
                                {
                                    icon: "mdi-map-marker-path",
                                    title: "Planejamento Estratégico"
                                }
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-language-php",
                                    title: "PHP"
                                },
                                {
                                    icon: "mdi-vuejs",
                                    title: "VueJS"
                                },
                                {
                                    icon: "mdi-restore",
                                    title: "Scrum"
                                },
                                {
                                    icon: "mdi-cogs",
                                    title: "Design Patterns"
                                },
                                {
                                    icon: "mdi-account-group",
                                    title: "Gestão de Performance da Equipe"
                                },
                            ]
                        },
                        {
                            position: "Tech Leader",
                            period: "Abril de 2022 à Novembro de 2023",
                            description: "Como Tech Leader, assumi a responsabilidade técnica dos painéis de mensageria, garantindo uma arquitetura de sistemas eficiente e a automação de processos com Docker e CI/CD. Liderei o desenvolvimento de rotinas automatizadas, criação de pipelines e melhorias de performance, além de apoiar a capacitação da equipe e monitoramento de KPIs. Também fui a principal referência técnica do time e colaborei na coordenação e evolução do grupo.",
                            softskills: [
                                {
                                    icon: "mdi-account-group",
                                    title: "Liderança de Equipe"
                                },
                                {
                                    icon: "mdi-lightbulb-on",
                                    title: "Tomada de Decisão Estratégica"
                                },
                                {
                                    icon: "mdi-chess-rook",
                                    title: "Pensamento Estratégico"
                                },
                                {
                                    icon: "mdi-bug-check",
                                    title: "Resolução de Problemas"
                                },
                                {
                                    icon: "mdi-handshake",
                                    title: "Colaboração e Trabalho em Equipe"
                                }
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-language-php",
                                    title: "PHP"
                                },
                                {
                                    icon: "mdi-vuejs",
                                    title: "VueJS"
                                },
                                {
                                    icon: "mdi-cogs",
                                    title: "CI/CD"
                                },
                                {
                                    icon: "mdi-cogs",
                                    title: "Design Repositories"
                                },
                                {
                                    icon: "mdi-cogs",
                                    title: "Design Patterns"
                                },
                                {
                                    icon: "mdi-drawing-box",
                                    title: "Design System"
                                },
                                {
                                    icon: "mdi-poll",
                                    title: "Arquitetura de Alta Disponibilidade"
                                },
                            ]
                        },
                        {
                            position: "Analista de Sistemas Sênior",
                            period: "Fevereiro de 2021 à Abril de 2022",
                            description: "No time de mensageria, desenvolvi e aperfeiçoei painéis de gerenciamento de SMS, e-mail e RCS. Trabalhei com Laravel e VueJS, implementei melhorias de performance e realizei análises de bugs e correções. Participei de reuniões estratégicas e contribui ativamente para a definição do roadmap de produto, agregando valor às decisões do time.",
                            softskills: [
                                {
                                    icon: "mdi-handshake",
                                    title: "Colaboração e Trabalho em Equipe"
                                },
                                {
                                    icon: "mdi-bug-check",
                                    title: "Resolução de Problemas"
                                },
                                {
                                    icon: "mdi-wave",
                                    title: "Adaptabilidade e Flexibilidade"
                                },
                                {
                                    icon: "mdi-rocket-launch",
                                    title: "Proatividade"
                                }
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-language-php",
                                    title: "PHP"
                                },
                                {
                                    icon: "mdi-vuejs",
                                    title: "VueJS"
                                },
                                {
                                    icon: "mdi-laravel",
                                    title: "Laravel"
                                },
                                {
                                    icon: "mdi-atom",
                                    title: "Atomic Design"
                                },
                                {
                                    icon: "mdi-sass",
                                    title: "SASS (SCSS)"
                                },
                                {
                                    icon: "mdi-restore",
                                    title: "Scrum"
                                },
                            ]
                        },
                        {
                            position: "Analista de Sistemas Pleno",
                            period: "Janeiro de 2020 à Fevereiro de 2021",
                            description: "No portal de negociação da empresa, usei Laravel para desenvolver e manter funcionalidades, trabalhando com um analista sênior. Focava em garantir qualidade de código e eficiência nas entregas. Também apoiei a integração de novas tecnologias e metodologias, otimizando o sistema e promovendo uma melhoria contínua.",
                            softskills: [
                                {
                                    icon: "mdi-handshake",
                                    title: "Colaboração e Trabalho em Equipe"
                                },
                                {
                                    icon: "mdi-comment-processing",
                                    title: "Comunicação Técnica"
                                },
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-language-php",
                                    title: "PHP"
                                },
                                {
                                    icon: "mdi-laravel",
                                    title: "Laravel"
                                },
                                {
                                    icon: "mdi-api",
                                    title: "RESTful API"
                                },
                                {
                                    icon: "mdi-api",
                                    title: "SOAP API"
                                },
                                {
                                    icon: "mdi-database-outline",
                                    title: "MySQL"
                                },
                                {
                                    icon: "mdi-docker",
                                    title: "Docker"
                                },
                            ]
                        }
                    ]
                },
                {
                    company: "VendPago Soluções de Pagamentos LTDA",
                    image: require("../../assets/experiences/logo_vendpago.jpg"),
                    timeline: [
                        {
                            position: "Programador Pleno",
                            period: "Janeiro de 2019 à Janeiro de 2020",
                            description: "Liderei o desenvolvimento de APIs REST para integrar sistemas internos usando PHP e ZendFramework. Cuidei da manutenção e aprimoramento dos painéis web e planejei atividades junto ao gerente de TI. Desenvolvi soluções sob medida e treinei estagiários, apoiando o crescimento da equipe e assegurando continuidade nos projetos.",
                            softskills: [
                                {
                                    icon: "mdi-circle",
                                    title: "Autonomia"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Capacidade de Treinamento"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Planejamento de Atividades"
                                },
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-language-php",
                                    title: "PHP"
                                },
                                {
                                    icon: "mdi-zend",
                                    title: "ZendFramework"
                                },
                                {
                                    icon: "mdi-api",
                                    title: "RESTful API"
                                },
                                {
                                    icon: "mdi-database",
                                    title: "PostgreSQL"
                                },
                                {
                                    icon: "mdi-application-outline",
                                    title: "Smarty Template"
                                },
                                {
                                    icon: "mdi-bootstrap",
                                    title: "Bootstrap"
                                },
                            ]
                        },
                        {
                            position: "Programador Júnior",
                            period: "Março de 2018 à Dezembro de 2018",
                            description: "Minha responsabilidade era corrigir bugs e desenvolver novas funcionalidades nos sistemas web, utilizando PHP e PostgreSQL. Com o tempo, assumi mais responsabilidades no desenvolvimento e colaborei com o time de TI para criar integrações e melhorar a experiência dos clientes.",
                            softskills: [
                                {
                                    icon: "mdi-circle",
                                    title: "Colaboração em Equipe"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Resiliência e Aprendizado Contínuo"
                                },
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-language-php",
                                    title: "PHP"
                                },
                                {
                                    icon: "mdi-zend",
                                    title: "ZendFramework"
                                },
                                {
                                    icon: "mdi-database",
                                    title: "PostgreSQL"
                                },
                                {
                                    icon: "mdi-bug",
                                    title: "Correção de Bugs"
                                },
                                {
                                    icon: "mdi-web",
                                    title: "Desenvolvimento Web"
                                },
                                {
                                    icon: "mdi-web-plus",
                                    title: "Integrações de Sistemas"
                                },
                                {
                                    icon: "mdi-application-outline",
                                    title: "Smarty Template"
                                },
                                {
                                    icon: "mdi-bootstrap",
                                    title: "Bootstrap"
                                },
                            ]
                        },
                        {
                            position: "Estagiário de Desenvolvimento Web",
                            period: "Outubro de 2017 à Março de 2018",
                            description: "Após demonstrar bom desempenho no suporte, fui promovido para a equipe de desenvolvimento. Trabalhei na manutenção e melhoria de sistemas internos, aprendendo PHP, ZendFramework e PostgreSQL. Essa experiência me deu uma sólida base em desenvolvimento web e integração de sistemas, além de me preparar para funções de maior responsabilidade.",
                            softskills: [
                                {
                                    icon: "mdi-circle",
                                    title: "Aprendizado Rápido"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Atenção aos Detalhes"
                                },
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-language-php",
                                    title: "PHP"
                                },
                                {
                                    icon: "mdi-zend",
                                    title: "ZendFramework"
                                },
                                {
                                    icon: "mdi-web",
                                    title: "Manutenção de Sistemas Internos"
                                },
                            ]
                        },
                        {
                            position: "Estagiário de Suporte Técnico",
                            period: "Março de 2017 à Outubro de 2017",
                            description: "Iniciei minha carreira no suporte técnico, auxiliando clientes na instalação e configuração de máquinas de venda automática para aceitar pagamentos eletrônicos. Nesse papel, adquiri experiência em atendimento ao cliente e solução de problemas técnicos. Essa etapa foi fundamental para meu desenvolvimento profissional, proporcionando uma base sólida para minha transição para o desenvolvimento de software.",
                            softskills: [
                                {
                                    icon: "mdi-circle",
                                    title: "Comunicação com Clientes"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Resolução de Problemas Técnicos"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Atendimento ao Cliente"
                                },
                            ],
                            hardskills: [
                                {
                                    icon: "mdi-circle",
                                    title: "Instalação e Configuração de Equipamentos"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Suporte Técnico"
                                },
                                {
                                    icon: "mdi-circle",
                                    title: "Conhecimento em Vending Machines"
                                },
                            ]
                        }
                    ]
                }
            ]
        };
    }
};
</script>