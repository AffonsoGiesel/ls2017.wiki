- Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas  

  cat -n filename.type  

- Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas  

  find . -type f -name "*.java"  

- Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em 
um dado diretório    

  ls -d Test.java | wc -l  

- Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main  

  ls -d main.java | wc -l  
 
- Qual a função do comando history?

  O comando history nos permite visualizar os últimos comandos executados pelo bash

- Qual o utilitário empregado para exibir a documentação de determinado comando?

  O comando help nos permite visualizar essas informações

- Qual a função do utilitário ou comando rsync?

  Através do rsync é possível:
  copiar (ou sincronizar) arquivos entre dois diretórios locais;
  copiar (ou sincronizar) arquivos de sua máquina local para um servidor remoto;
  copiar (ou sincronizar) arquivos de um servidor remoto para sua máquina local;
  listar os arquivos de um diretório no servidor remoto (como um "remote ls").

- Qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?

  tail <filename>




