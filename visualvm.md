## VisualVM & jMonkeyEngine  

### Aula 12: 18/10/2017

Conforme a Wikipedia, “profiling é uma forma de análise dinâmica de um programa que mede, por exemplo, o uso de memória ou tempo de um programa, ou ainda a frequência e duração de chamadas de funções. Frequentemente profiling serve para ajudar a otimizar um programa.” Em atividade anterior vimos ferramentas para análise estática de um programa e, conforme esta definição, profiling é uma estratégia de análise dinâmica. 

Uma das ferramentas gratuitas para profiling da máquina virtual Java é a VisualVM. Conforme plano da disciplina, nossa atividade nessa aula é compreendermos o que uma ferramenta como VisualVM pode fazer para a compreensão do comportamento de um programa. Nesse sentido, novamente, escolha um software a ser analisado e faça uso da VisualVM para coletar informações sobre o comportamento do software selecionado. Colete as informações geradas pelo VisualVM e as registre na wiki de nome visualvm. As informações devem incluir capturas de telas da execução da VisualVM, por exemplo, além de um pequeno relatório indicando as principais características desta ferramenta. 

Resultado esperado: conhecer a existência de ferramentas como esta e os recursos que oferecem.

Tendo em vista o CONPEEX 2017, a aula 12 não será presencial. 
Atividades supervisionadas (1 hora): continuação da documentação da wiki visualvm.



O software escolhido para ser analisado utilizando-se o VisualVM 1.3.9 foi o **jMonkeyEngine** (http://jmonkeyengine.org/), que é uma _game engine_ livre e de código aberto, desenvolvida especialmente para desenvolvedores de jogos Java que desejam criar jogos em 3D usando tecnologia moderna. O software é totalmente programado em Java, e destinado a ampla acessibilidade e implantação rápida.

A seguir encontram-se algumas capturas de tela detalhando o funcionamento da aplicação ao analisar o jMonkeyEngine.

![Captura 1](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/1.PNG)

![Captura 2](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/2.PNG)

![Captura 3](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/3.PNG)

![Captura 4](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/4.PNG)

![Captura 5](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/5.PNG)

![Captura 6](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/6.PNG)

![Captura 7](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/7.PNG)

![Captura 8](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/8.PNG)

![Captura 9](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/9.PNG)

![Captura 10](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/10.PNG)

![Captura 11](https://github.com/AffonsoGiesel/ls2017/blob/master/Capturas%20VisualVM/11.PNG)

Assim que o VisualVM é iniciado, ele encontra as JVM’s iniciadas na máquina local e as mostra no dock “Applications”. A partir deste menu é possível acessar as várias informações. Ainda no dock em “Remote” é possível registrar uma JVM em outro computador remoto. Basta para isso habilitar a porta JMX para a conexão.

Vale mencionar que a aba “Overview” já traz algumas informações interessantes sobre a aplicação, como o número do processo, a classe principal de execução da aplicação, versão da JVM e seus argumentos. Já aba “Monitor” temos os gráficos que são atualizados a cada segundo(o tempo pode ser configurado). Ainda a partir desta aba, podemos invocar um “Full Garbage Collection” através do botão “Perform GC” e também podemos fazer um “Heap Dump”, que gravará um snapshot em arquivo “.hprof” contendo várias informações do que havia na heap naquele momento.

Vale destacar ainda, o gráfico da  “Heap”, que mostra o que a aplicação está consumindo e o tamanho reservado. Este gráfico em particular pode ser bastante útil quando estamos tentando ajustar os argumentos da JVM relacionados ao uso de memória. 

Em “Profiler”, temos uma poderosa ferramenta onde podemos analisar o desempenho da aplicação em relação à CPU e memória(botões “CPU” e “Memory” respectivamente). No exemplo abaixo, o VisualVM está fazendo o profiling analisando o uso da CPU. Perceba em “Profiling results” – atualizado automaticamente – o tempo que cada método levou para ser executado e a quantidade das invocações. Ainda em “Profiling results” é possível resetar os resultados, criar snapshots, salvar e exportar os resultados.

Em “Sampler” também podemos analisar o desempenho da aplicação em relação ao uso da CPU e memória.
Apesar do objetivo ser basicamente o mesmo de profiling, há diferenças importantes à se saber:

Sampler – funciona pegando vários thread dumps e analisando stack traces da execução. É mais rápido, porém menos preciso, uma vez que não exige alterações em runtime no seu bytecode (o que poderia ser um risco para a aplicação).

Profiler – executando o profiling, suas classes e métodos serão “instrumentas” para que os mesmos se reportem sempre quando forem invocados. É mais preciso, uma vez que o método sempre reporta quando é invocado e não apenas quando um dump é feito. Porém, isso significa que os bytecodes de suas classes serão modificados, o que pode afetar(mesmo “quebrar”) a execução da sua aplicação.

Todas as threads podem ser visualizadas na aba “Threads”. Aqui você pode ver os estados das threads, e em “Details” ainda pode conferir o tempo em que determinada thread está executando.  

O visualizador mostra o consumos das etapas na estrutura da heap e também gráficos em tempo real.

Com esta quantidade razoável de informações e ferramentas para análise, podemos tirar muito proveito do VisualVM para analisarmos a performance de nossas aplicações Java.