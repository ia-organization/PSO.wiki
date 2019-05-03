# Análise da Otimização por Enxame de Partículas
Trata-se de uma técnica  de  computação  evolucionária  baseada  em dinâmica  de  populações.  Foi  desenvolvida  por  James  Kennedy,  um  psicólogo  social,  e por  Russell  Eberhart,  um  engenheiro  elétrico,  em  1995,  inspirada  na  simulação  de  um sistema    social    simplificado. Este Algoritmo foi inspirado no comportamento e na dinâmica dos movimentos dos pássaros, insetos e peixes, e é muito utilizado em problemas de otimização para encontrar minímos ou máximos de um determinado problema, como minimizar movimentos em um pátio de manobras de trens ou maximizar produção de algum produto. Este  método  consiste  na  otimização  de  uma função  objetivo  através  da  troca  de  informações  entre  indivíduos  (partículas)  de  uma população (enxame).
O algoritmo básico de otimização por enxame de partículas pode ser descrito brevemente utilizando os seguintes passos: dada uma população inicial de partículas, atualiza-se o vetor posição a partir do vetor velocidade de cada partícula até que se atinja o critério de parada pré-definido. Em nosso caso, é o número de iterações que serão feitas pelo programa.

# Explanação
A seguir, uma breve explicação de como funciona o algoritmo.

Aqui é criada a classe Particle que irá representar as partículas que possuem suas variáveis de velocidade(v1 e v2) e posição (x1 e x2): 

	class Pbest:
		x1 = None
		x2 = None
		value = None

	class Gbest:
		x1 = 99999
		x2 = 99999
		value = 99999

	class Particle:
		def __init__(self, v1, v2, x1, x2):
			self.v1  = v1
			self.v2 = v2
			self.x1 = x1
			self.x2 = x2
			self.pBest = Pbest()


		def f6_Schaffer(self):
			return 0.5 + (math.sin(math.sqrt(self.x1**2 + self.x2**2))**2 - 0.5)/(1+ 0.001*(self.x1**2 + self.x2**2))**2

		def fPbest(self, fp):
			if self.pBest.value == None:
				self.pBest.value = fp
				self.pBest.x1 = self.x1
				self.pBest.x2 = self.x2
			elif self.pBest.value > fp:
				self.pBest.value = fp
				self.pBest.x1 = self.x1
				self.pBest.x2 = self.x2

A função f6_Schaffer é a função de aptidão que corresponde à optimalidade da solução do problema. A função fPbest faz apenas a comparação entre as melhroes posições encontradas pelas partículas.

É feita a inicialização de algumas constantes para o problema

	QTD_PARTICLE = 20
	domMin = -100
	domMax = 100
	vMax = 15
	vMin = -15
	
	particle_list = []
	gbest = Gbest()
	#constantes de inércia
	c1 = c2 = 2.05

Assim como as velocidades iniciais de cada partícula são definidas de forma aleatória

	INITIAL_V1 = random.randint(vMin,vMax)
	INITIAL_V2 = random.randint(vMin,vMax)

Inicialização aleatoria da posição inicial (x) de cada partícula p de P:

	for i in range (QTD_PARTICLE):
		x1 = random.randint(domMin,domMax)
		x2 = random.randint(domMin,domMax)
		particle_list.append(Particle(INITIAL_V1, INITIAL_V2, x1, x2))

Cada partícula tem calculada sua função de aptidão:
	
	for i in range(QTD_PARTICLE):
            fp = particle_list[i].f6_Schaffer()
            
            particle_list[i].fPbest(fp)

Se o pBest da partícula for o melhor de todas as partículas, então é guardado como o gBest:

	if particle_list[i].pBest.value < gbest.value:
                gbest.value = particle_list[i].pBest.value
                gbest.x1 = particle_list[i].pBest.x1
                gbest.x2 = particle_list[i].pBest.x2
                

Cálculo da velocidade da partícula para a próxima iteração, utilizando as componentes cognitivas e sociais. Além disso é feita a atualização da velocidade e da posição considerando os limites do domínio:

	particle_list[i].v1 = v1 + c1*r1*(particle_list[i].pBest.x1 - x1) + c2*r2*(gbest.x1 - x1)
        particle_list[i].v2 = v2 + c1*r1*(particle_list[i].pBest.x2 - x2) + c2*r2*(gbest.x2 - x2)

	# delimitação de velocidade entre -15 e 15
            if particle_list[i].v1 > vMax:
                particle_list[i].v1 = vMax
            if particle_list[i].v1 < vMin:
                particle_list[i].v1 = vMin

            if particle_list[i].v2 > vMax:
                particle_list[i].v2 = vMax
            if particle_list[i].v2 < vMin:
                particle_list[i].v2 = vMin

            particle_list[i].x1 = x1 + particle_list[i].v1
            particle_list[i].x2 = x2 + particle_list[i].v2


            # delimitação do domínio
            if particle_list[i].x1 > domMax:
                particle_list[i].x1 = domMax
                particle_list[i].v1 = 0

            if particle_list[i].x2 > domMax:
                particle_list[i].x2 = domMax
                particle_list[i].v2 = 0

            if particle_list[i].x1 < domMin:
                particle_list[i].x1 = domMin
                particle_list[i].v1 = 0

            if particle_list[i].x2 < domMin:
                particle_list[i].x2 = domMin
                particle_list[i].v2 = 0


Para armazenar as melhores posições encontradas foi utilizado a estrutra de um dicionário:
	
		lst_gbest.append(gbest.value)
		dic[k] = [lst_gbest[:]]


Finalmente a função para gerar o arquivo CSV:

	def printPorColuna(dic):
	    aux= ''
	    lst = []
	    for key in range(len(dic[0])):
		aux += str(key)
		for i in range(len(dic)):
		    aux += "\t" + str(dic[i][key])
		
		lst.append(aux)
		aux= ''            

	    for valor in lst:
		print(valor.replace('.', ','))
	
# Execução
POWERSHELL
Comando para rodar mais de uma vez concatenando o arquivo csv:

	for($i=0; $i -le 10; $i++){python .\PSO.py NUM >> NOME.csv}

Comando para executar apenas uma vez:

	python .\PSO.py NUM > NOME.csv


Terminal Linux
Comando para rodar mais de uma vez concatenando o arquivo CSV

	for i in $(seq 1 10); do python PSO.py NUM >> NOME.csv

Comando para Executar apenas uma vez
	
	python PSO.py NUM > NOME.csv


Onde:
 - NOME: Nome do arquivo desejado
- NUM: Número de iterações a serem realizadas (condição de parada).


# Resultados
Estes resultados foram obtidos após a execução por dez vezes seguidas do algoritmo. Os dados foram armazenados em arquivo csv e feito o cálculo da média, dos valores mínimos encontrados e do desvio padrão, gerando assim os gráficos abaixo.

![20 iterações](https://github.com/ia-organization/PSO/blob/master/Resultados/graficoPSO20.JPG?raw=true)

Minimo total = 0,009720362

Média = 0,097152563

![50 iterações](https://github.com/ia-organization/PSO/blob/master/Resultados/graficoPSO50.JPG?raw=true)

Minimo total = 0,000389762

Média = 0,041195202

![100 iterações](https://github.com/ia-organization/PSO/blob/master/Resultados/graficoPSO100.JPG?raw=true)

Minimo total = 0,008288455

Média = 0,032103717
 
Percebe-se o comportamento do gráfico bem semelhante à uma função exponencial decrescente, a^x quando 0 < a < 1, entretanto, sem valores negativos para x, pois trata-se das iterações realizadas no algoritmo.


# Referencia
[Uma Análise da Otimização por Enxame de Partículas e suas Aplicações](https://ava.cefor.ifes.edu.br/pluginfile.php/297717/mod_resource/content/1/sbc_template_v03.pdf)

[Especificação Trabalho 2](https://ava.cefor.ifes.edu.br/pluginfile.php/297712/mod_resource/content/2/Especificacao_trab2_PSO_2019_1.pdf)
