# Análise da Otimização por Enxame de Partículas
Trata-se de uma técnica  de  computação  evolucionária  baseada  em dinâmica  de  populações.  Foi  desenvolvida  por  James  Kennedy,  um  psicólogo  social,  e por  Russell  Eberhart,  um  engenheiro  elétrico,  em  1995,  inspirada  na  simulação  de  um sistema    social    simplificado. Este Algoritmo foi inspirado no comportamento e na dinâmica dos movimentos dos pássaros, insetos e peixes, e é muito utilizado em problemas de otimização para encontrar minímos ou máximos de um determinado problema, como minimizar movimentos em um pátio de manobras de trens ou maximizar produção de algum produto. Este  método  consiste  na  otimização  de  uma função  objetivo  através  da  troca  de  informações  entre  indivíduos  (partículas)  de  uma população (enxame).
O algoritmo básico de otimização por enxame de partículas pode ser descrito brevemente utilizando os seguintes passos: dada uma população inicial de partículas, atualiza-se o vetor posição a partir do vetor velocidade de cada partícula até que se atinja o critério de parada pré-definido. Em nosso caso, é o número de iterações que serão feitas pelo programa.

# Explanação
A seguir, uma breve explicação de como funciona o algoritmo.

Aqui é criada a classe Particle que irá representar as partículas que possuem suas variáveis de velocidade(v1 e v2) e posição (x1 e x2): 

	class Particle:`
		def __init__(self, v1, v2, x1, x2, pBest = None):
			self.v1  = v1
			self.v2 = v2
			self.x1 = x1
			self.x2 = x2
			self.pBest = pBest


		def f6_Schaffer(self):
        		return 0.5 + (math.sin(math.sqrt(self.x1**2 + self.x2**2))**2 - 0.5)/(1+ 0.001*(self.x1**2 + self.x2**2))**2


		def fPbest(self, fp):
			if self.pBest == None:
				self.pBest = fp
			elif self.pBest > fp:
				self.pBest = fp

A função f6_Schaffer é a função de aptidão que corresponde à optimalidade da solução do problema. A função fPbest faz apenas a comparação entre as melhroes posições encontradas pelas partículas.

É feita a inicialização de algumas constantes para o problema

	QTD_PARTICLE = 20
	domMin = -100
	domMax = 100
	vMax = 15
	vMin = -15
	
	particle_list = []
	gbest = 100000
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

	if particle_list[i].pBest < gbest:
                gbest = particle_list[i].pBest
                

Cálculo da velocidade da partícula para a próxima iteração, utilizando as componentes cognitivas e sociais. Além disso é feita a atualização da velocidade e da posição considerando os limites do domínio:

	particle_list[i].v1 = v1 + c1*r1*(particle_list[i].pBest - x1) + c2*r2*(gbest - x1)
	particle_list[i].v2 = v2 + c1*r1*(particle_list[i].pBest - x2) + c2*r2*(gbest - x2)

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
	
	lst_gbest.append(gbest)
        dic[k] = [lst_gbest[:]]

**Buscando o nó objetivo** - Este loop percorre a lista aberta verificando o nó de menor custo e o adicionando na lista fechada. Após isso é feita a verificação se o nó em questão é o nó objetivo, se sim é retornada a lista dos nós que compõem o caminho, caso contrário o nó é expandido e é feito o cálculo dos custos de seus filhos, sendo o de menor custo adicionado na lista aberta e retornando ao início do loop.

		
# Execução
POWERSHELL
COMANDO PARA RODAR MAIS DE UMA VEZ CONCATENANDO O ARQUIVO CSV
for($i=0; $i -le 10; $i++){python .\PSO.py NUM >> NOME.csv}

COMANDO PARA RODAR UMA VEZ
python .\PSO.py NUM > NOME.csv

ONDE:
 - NOME: NOME DO ARQUIVO QUE VOCÊ DESEJA
- NUM: NÚMERO DE ITERAÇÕES

# Referencia
[Código fonte](https://ava.cefor.ifes.edu.br/pluginfile.php/297717/mod_resource/content/1/sbc_template_v03.pdf)
