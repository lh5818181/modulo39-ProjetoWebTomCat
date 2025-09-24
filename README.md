# Projeto: webapp-tomcat-ebac

### Descrição
Este projeto é uma aplicação web simples desenvolvida em Java, utilizando Maven para gerenciamento de dependências e Apache Tomcat como servidor de aplicações. O objetivo é demonstrar o processo de criação de uma aplicação Java Web e seu posterior deploy.

### Tecnologias Utilizadas
* **Linguagem:** Java 8+
* **Build Tool:** Apache Maven
* **Servidor de Aplicações:** Apache Tomcat
* **Ambiente de Desenvolvimento:** Visual Studio Code
* **Bibliotecas:** Jakarta EE (Servlet, JSP)

### Instruções de Instalação e Execução
1.  **Pré-requisitos:** Certifique-se de ter o JDK (Java Development Kit), Maven e Apache Tomcat instalados na sua máquina.
2.  **Clonar o repositório:**
    ```
    git clone [https://github.com/SEU_USUARIO/webapp-tomcat-ebac.git](https://github.com/SEU_USUARIO/webapp-tomcat-ebac.git)
    cd webapp-tomcat-ebac
    ```
3.  **Compilar e gerar o arquivo .war:**
    ```
    mvn clean package
    ```
    Este comando irá gerar o arquivo `webapp-tomcat-ebac.war` no diretório `target/`.

### Como Subir a Aplicação no Tomcat
1.  **Inicie o Tomcat:** Abra o terminal na pasta de instalação do Tomcat e execute o comando:
    * **Windows:** `bin\startup.bat`
2.  **Deploy:** Copie o arquivo `webapp-tomcat-ebac.war` gerado no passo anterior e cole-o no diretório `webapps` da sua instalação do Tomcat.
3.  **Acesse a aplicação:** Abra o navegador e acesse a URL: `http://localhost:8080/webapp-tomcat-ebac/`
    * Para a Servlet, acesse: `http://localhost:8080/webapp-tomcat-ebac/hello`

### Contato do Desenvolvedor
* **Nome:** Luis Henrique
* **Email:** lh5818181@gmail.com
* **GitHub:** https://github.com/lh5818181