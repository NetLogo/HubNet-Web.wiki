# Setting Up HubNet Web

## Dependencies

  * [JDK](https://jdk.java.net/)
    * [Set your `$JAVA_HOME`](https://docs.oracle.com/cd/E19182-01/821-0917/inst_jdk_javahome_t/index.html)
  * [SBT](https://www.scala-sbt.org/download.html)
    * Get SBT onto your `$PATH`
  * NPM (best acquired through [NVM](https://github.com/nvm-sh/nvm#installing-and-updating))
    * Once NVM is set up, [set your global NPM](https://github.com/nvm-sh/nvm#usage)

## Running Locally

### Galapagos

  * [Clone it](https://github.com/NetLogo/Galapagos/)
  * Enter the repository and checkout the `wip-hnw` branch
  * Execute `sbt run`
  * Query http://localhost:9000 in your browser
    * The first time, it may take a couple of minutes to download, compile, and load

### HubNet Web

  * Make sure that you have Galapagos already running
  * [Clone HubNet Web](https://github.com/NetLogo/HubNet-Web)
  * Enter the repository and run `npm install`
    * Afterwards, run `./lint`; if it has nothing to say, the JS side of things is set up correctly
  * Execute `sbt run`
  * Query http://localhost:8080 in your browser