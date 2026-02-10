u# Indice




## LAB00 - Uso do Wireshark e HTTP
[link](https://www.dropbox.com/scl/fi/7rp11q9w72hbjhl678ugt/Uso-do-Wireshark.docx?rlkey=b4klnpokgy4919ldsa5nkzvlj&e=1&dl=0)

### Dúvidas:
- Porque usar o Wireshark e não o terminal?
	Basicamente o Wireshark organiza a "bagunça" que vemos no terminal, facilitando a compreensão da estrutura dos protocolos.
- O sistema Linux me atrapalharia nisso? Já que ele funciona de uma forma diferente do windows?
	No lab não faz tanta diferença, mas em termos práticos, o Linux ajuda a aprofundar absurmente mais que o Windows.
- Porque chamamos o Wireshark de sniffer?
	O termo correto seria farejador de pacotes, mas o termo sniffer ficou famoso porque o Wireshark se comporta como um cachorro buscando algo, ou seja ele fica farejando tudo que passa, os pacotes que chegam, mesmo que nem seja pra ele.
- Como é a transmissão de pacotes?
	O pacote é enviado como uma matrioska(encapsulado) numa fila de tranmissão. Para ler, o computador retira as camadas de cada pacote assim que ele chega (não espera a transmissão toda acabar). E fisicamente, as camadas de fora (cabeçalhos) chegam primeiro, tranzendo o núcleo(dados) protegido lá dentro.
		Ou seja, ele não espera a transmissão toda acabar, ele vai lendo em tempo real pacote por pacote.
- Qual a diferença da `enp2s0` e a `wlp3s0`, já que ambas são Ethernet?
	ENP2S0:
		en: Ethernet
		p2s0: Indica a localização da placa da minha placa-mãe (Barramento PCI 2, Slot 0)
		> Basicamente, a entrada para um cabo de rede (RJ45). Se eu não tivesse usando ela apareceria sem trafégo.
	WLP3S0:
		wl: wireless lan
		p3s0: Indica a localização fisica (Barramento PCI 3, Slot 0)
		> Basicamente, a placa de WIFI
- Porque mesmo tentando que nem uma condenada eu não consegui de jeito nenhum pegar o protocolo HTTP pelo firefox no fedora?
	Mesmo que seguisse o tutorial de cor e salteado, o Firefox tem a teimosia de segurança, de que se ele percebeu que o servidor suporta criptografia, ele vai mudar o protocolo de HTTP(porta 80) para HTTPS/TLS (porta 443) ou QUIC nas minhas costas.
		SOLUÇÃO: Rodar dentro do terminal o comando:
		`wget http://gaia.cs.umass.edu/wireshark-labs/INTRO-wireshark-file1.html`
###### O que é "Pacote de Retorno" e "200 OK"?
> Como no protocolo HTTP (linguagem que o navegador fala com o servidor), tudo fundiona na base do Request e Response. o `200 OK` é basicamente o código universal para "Sucesso!"
> 	Equivale ao servidor dizer: "Eu recebi seu pedido, encontrei o arquivo que você queria, e ele está aqui dentro deste pacote."
##### O quue é IP Público UMass?
> UMass = University of Massachusetts, onde o servidor `gaia.cs.umass.edu` está ligado fisicamente
> IP Público = Como se fosse o endereço de rua. Qualquer computador no mundo consegue achaar esse número.
> IP Privado(o meu) = É um endereço interno, como se fosse uma sala dentro da UF. Só quem estiver dentro pode achar esse número. Para sair para a internet, meu roteador vai "traduzir" meu endereço, mas isso vamos ver em NAT

###### Porque usar um ou outro no Terminal: CURL x WGET:
> CURL = "Canivete suíço dos protocolos". Resumidamente, ele serve para testar e inspecionar comunicações entre cliente e servidor.
> 	Nível = Aplicação
> GET = Método do protocolo HTTP, serve para solicitar um recurso ao servidor sem alterar seu estado.
> 	Nível = Protocolo
> WGET = É uma feramenta de linhad e comando focada em download de recursos da web. Serve basicamente pra baixar
> 	Nivel = Aplicação

### PERGUNTAS DO LAB:
#### Parte 1: 	`wget http://gaia.cs.umass.edu/wireshark-labs/INTRO-wireshark-file1.html`
##### 01. Intuitivamente, qual seria o endereço que identifica seu computador e o endereço do computador que possui a página web acessada?
> Aparecem na linha onde diz GET no HTTP:
> 	**Meu computador**: 172.17.17.69 (Source) - Endereço de rede privada
> 	**Computador endereço**: 128.119.245.12 (Destination) - Endereço público da UMass

##### 02. Enumere todos os protocolos da pilha de protocolos
> Aparece na linha 71 e nas outras abaixo também:
> 	**1. FRAME (Physical Layer):** Camada física
> 	**2. Ethernet II (Data Link Layer):** Protocolo de Enlace
> 	**3. Internet Protocol Version 4 (Network Layer):** O protocolo IP.
> 	**4. Transmission Control Protocol (Transport Layer):** O protocolo TCP.
> 	**5. Hypertext Transfer Protocol (Application Layer):** O protocolo HTTP.
> 	
##### 03. No navegador apareceu a mensagem “Congratulations! You've downloaded the first Wireshark lab file!”. Procure onde aparece essa mensagem no wireshark.
> Aparece na linha 74:
> 	Pacote de retorno (200 OK):
> 		![[Pasted image 20260210190415.png]]
#### Procure no google o que seria o “time” da listagem de pacotes capturados.
> Segunda coluna, mostra o tempo relativo (em segundos)desde o inicio da caputura. 
> Em análise de redes, a hora do dia não importa tanto quanto a **latência** (a demora entre os eventos).

#### Parte 2: 	`wget http://gaia.cs.umass.edu/wireshark-labs/INTRO-wireshark-file1.html`
> Acontece a mesma coisa, a estrutura é a mesma. Apenas deu erro ao encontrar o site, mas a estrutura de transporte, pilha, não muda só porque deu erro. O que vai mudar é a resposta que recebemos em texto. E ao inves de `200 OK` vai dar `404 NOT FOUND`
> 	![[Pasted image 20260210192934.png]]


---
# LAB01 - Protocolos HTTP DNS
OBS: Estou fazendo no terminal porque penei pra fazer no Firefox e acabou não dando certo, então to dentro do terminal Linux
## Questões sobre o HTTP
### 1.1 Interação básica do HTTP
==OBSERVAÇÃO:== Utilizei o terminal, porque o meu navegador estava utilizando HTTPS mesmo seguindo o passo a passo do LAB0, e também acho mais didático ir pelo terminal. 
![[Pasted image 20260210201443.png]]
#### Questões:
##### 1. Qual a URL acessada?
> `http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html](http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html`
![[Pasted image 20260210203040.png]]
##### 2. Versão do HTTP do navegador e do servidor web acessado.
> HTTP/1.1:
![[Pasted image 20260210203202.png]]
##### 3. Linguas que o navegador aceita
> Qualquer uma, não foi especificado, aceitando o padrão do servidor. Devido a isso no Wireshark não apareceu nenhum cabeçalho especificando a linguagem.
```
> Accept: */*
```
![[Pasted image 20260210203232.png]]##### 04. Código de status retornado do servidor para o navegador.
> Resposta foi 200 OK
```
< HTTP/1.1 200 OK
```
![[Pasted image 20260210203252.png]]
##### 05. HTTP persistente ou não persistente:
> Precisei pesquisar para responder:
> 	HTTP Não Persistente = O navegador abre uma conexão TCP, baixa um arquivo e fecha. Para baixar a imagem que está no site, ele tem que abrir outra conexão;
> 	HTTP Persistente = O navegador abre uma conexão TCP, e aproveita a "mesma estrada" para baixar imagens, o CSS, a logo, tudo de uma vez. Mais rápido e efetivo
> Por padrão o HTTP é persistente, mas podemos ver que a conexão é persistente apartir da ultima linha, que deixa aberto por um tempo, dizendo que está intacta, ou seja não fecha imediatamente:
```
> * Connection #0 to host gaia.cs.umass.edu left intact
```

##### 06. Última modificação do arquivo HTML do servidor.
> No Wireshark eu preciso alterar a coluna de "TIME" para o horário real, senão vai apenas mostrar quanto tempo depois do start. Mas se formos pelo terminal vemos que a última modificação foi:
```
< Last-Modified: Tue, 28 Oct 2025 05:59:01 GMT
```
![[Pasted image 20260210203452.png]]
##### 07. 1. Número de bytes de conteúdo retornado ao navegador.
```
< Accept-Ranges: bytes
< Content-Length: 128
```
![[Pasted image 20260210203512.png]]