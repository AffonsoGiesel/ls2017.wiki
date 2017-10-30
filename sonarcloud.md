### Aula 13: 25/10/2017

Tendo em vista o problema físico com os labs nossa aula de hoje será não presencial. Detalhes serão colocados aqui em breve. Importante estarei na minha sala durante a aula para atendimento.
Aula de hoje será “não presencial”. Estarei na minha sala pronto para atender os estudantes. Quem desejar fazer uso do laboratório assim fará, basta entrar em contato comigo. Nem todos provavelmente farão tendo em vista o calor e a ausência de tratamento do ar (refrigeração). As atividades pertinentes às presenças e a avaliação desta aula estão descritas abaixo.
Dando continuidade ao plano da disciplina, a atividade do encontro de hoje visa “ler” softwares existentes e ambientar-se com a organização e qualidade deles. Essa leitura dar-se-á por meio da análise estática de código open source, em particular, de uma ferramenta para análise estática de código, o SonarJava, empregado pelo Sonarqube e que pode ser utilizado gratuitamente por produtos open source via https://sonarcloud.io. O resultado da análise estática feita por esta ferramenta sobre a própria encontra-se aqui. Esse projeto cujo link foi fornecido possui quantas linhas de código? Quantos “bugs” conhecidos? Há “code smells”? Quantos testes fazem parte do projeto? Há muito código duplicado? Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade. Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%? Responda estas questões em wiki específica: sonarcloud.
Atividades supervisionadas (1 hora): continuidade das tarefas identificadas acima.  

### Esse projeto cujo link foi fornecido possui quantas linhas de código?  
65,729  

### Quantos “bugs” conhecidos?  
0

### Há “code smells”? 
Sim, existem 184 "code smells" e mais 6 identificados no novo código.  

### Quantos testes fazem parte do projeto?  
Foram realizados 2322 testes de unidade no projeto.  

### Há muito código duplicado?  
1.4% do código é duplicado.

### Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.
No arquivo SonarQube Java :: Front-endsrc/.../java/org/sonar/java/se/checks/UnclosedResourcesCheck.java poderia se usar a já definida constante 'GET_RESULT_SET' ao invés de se usar a duplicata 'getResultSet'.  

### Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?  
Essa seria a classe src/main/java/org/sonar/plugins/java/api/tree/BaseTreeVisitor.java que possui 99.5% de cobertura.
