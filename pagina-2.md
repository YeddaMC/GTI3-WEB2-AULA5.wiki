4. Considere um array com IDs de chamados e seus status (aberto, em andamento, concluído).
$chamados = [
101 => "aberto",
102 => "concluído",
103 => "em andamento",
104 => "aberto"
];
FUP em PHP para:
• Contar quantos chamados há em cada status.
• Calcular a porcentagem de chamados resolvidos.
• Listar os IDs dos chamados abertos.

INSTITUTO FEDERAL DO PARANÁ - CAMPUS PINHAIS
DESENVOLVIMENTO WEB - PROF. EDUARDO TIEPPO
EXERCÍCIOS - PHP: ARRAYS

2/4
INSTITUTO FEDERAL
Paraná
Campus Pinhais

5. Considere um array de cursos e quantidade de alunos matriculados:
$cursos = ["PHP" => 25, "Python" => 30, "Redes" => 20];

FUP em PHP para:
• Exibir o total de alunos matriculados.
• Mostrar o curso com mais alunos.
• Exibir o percentual de alunos por curso.
Monte a saída simulando um
dashboard (use HTML + CSS),
com destaque para os dados e
uma aparência visual agradável.
Use cores, caixas, ícones ou
barras (simples) para deixar a
interface mais intuitiva.
Se quiser, aproveite ainda para
testar os elementos de layout
prontos disponíveis no
Bootstrap, como barras de
progresso.

6. Considere um array com nomes de funcionários e os dias da semana em que fazem plantão:
$plantao = [
"João" => ["segunda", "quarta"],
"Ana" => ["terça", "quinta"],
"Carlos" => ["sexta"]
];
FUP em HTML que:
• Permita que o usuário informe um dia da semana; ou
• Um nome de funcionário a ser utilizado para busca.
Depois, FUP em PHP para:
• Mostrar quem está de plantão num dia informado.
• Exibir todos os dias de plantão de um funcionário informado.

+
+

INSTITUTO FEDERAL DO PARANÁ - CAMPUS PINHAIS
DESENVOLVIMENTO WEB - PROF. EDUARDO TIEPPO
EXERCÍCIOS - PHP: ARRAYS

3/4
INSTITUTO FEDERAL
Paraná
Campus Pinhais

7. A empresa Irresistível Fashion Point das Roupas (IFPR) deseja bonificar seu melhor vendedor a cada 6
meses. Para isso, a cada mês os vendedores são ranqueados de acordo com o seu total de vendas. Ao final
de 6 meses, o vendedor com o melhor ranking médio é escolhido para receber a bonificação.
Considere o seguinte array associativo de vendas mensais, onde os índices são os vendedores, e as vendas
estão representadas mês a mês, em reais:

$vendas = [
"Ana Souza" => [7500, 7500, 8200, 7800, 8300, 8900],
"Camila Silva" => [10600, 11500, 11200, 10800, 10500, 11000],
"Carlos Rodrigues" => [11200, 9800, 11500, 10500, 12000, 11000],
"João da Silva" => [12000, 9000, 11000, 13000, 8500, 9800],
"Laura Oliveira" => [9500, 8000, 7800, 8500, 9400, 9200],
"Lúcia Costa" => [9200, 8600, 9400, 10000, 9800, 10200],
"Marcos Almeida" => [8900, 9700, 8500, 9200, 7800, 8200],
"Maria Santos" => [8500, 11000, 9500, 10500, 11500, 9000],
"Pedro Oliveira" => [9800, 8800, 10200, 9700, 9000, 10800],
"Ricardo Santos" => [8000, 8700, 9200, 8900, 9300, 8600]
];

FUP em PHP para:
• Exibir o ranking final dos vendedores,
destacando o vendedor com a menor média de
ranking (o vencedor da bonificação).
Exemplo de saída:
Nome do Vendedor Ranking Médio
Carlos Rodrigues 2,0
Camila Silva 2,1
João da Silva 3,8
Maria Santos 4,6
Pedro Oliveira 5,0
Lúcia Costa 5,5
Laura Oliveira 7,3
Marcos Almeida 7,7
Ricardo Santos 7,7
Ana Souza 9,3

INSTITUTO FEDERAL DO PARANÁ - CAMPUS PINHAIS
DESENVOLVIMENTO WEB - PROF. EDUARDO TIEPPO
EXERCÍCIOS - PHP: ARRAYS

4/4
INSTITUTO FEDERAL
Paraná
Campus Pinhais
8. Obtenha o formulário HTML disponível juntamente com essa lista no site do professor. Depois:
a) FUP em PHP que receba os dados vindos do formulário e exiba-os em tela. Formate a exibição dos
dados utilizando HTML (e opcionalmente CSS) de maneira adequada na página PHP.
b) Envie o formulário sem selecionar opção alguma. O que acontece? Antes de prosseguir, use seus
conhecimentos em programação e em variáveis e tente supor porque isto ocorre.
c) A função isset() verifica se uma determinada variável está definida, retornando TRUE caso a
variável exista e tenha valor diferente de null. Sua sintaxe é ilustrada a seguir.
isset($variavel)
// Retorna TRUE ou FALSE (TRUE se $variavel existe e é  de NULL
Lembre-se ainda que o comando "$_POST["campo"]", usado para recuperar dados de um
formulário, nada mais é que um array associativo superglobal do PHP de nome $_POST, ou em termos
mais simples, uma variável especial. Portanto, também é possível testar sua existência, como ilustrado
a seguir.
isset($_POST["campo"])
Faça um controle em sua página PHP (quando necessário) usando a função isset() para verificar se
os campos vindos do formulário foram realmente informados (utilize uma estrutura de controle para
auxiliar na verificação).
d) Experimente acessar diretamente a página PHP (sem passar pela página HTML). Algum problema
com o controle de variáveis?
A variável superglobal $_SERVER armazena informações sobre o documento que está sendo
executado. Dentro dela, é possível encontrar qual foi o método utilizado para acessar a página (por
exemplo, o método POST). Veja a sintaxe abaixo que testa se a página veio de uma requisição POST:
if ($_SERVER['REQUEST_METHOD'] == 'POST') {...}
Adicione uma estrutura que apenas colete as informações do formulário se o acesso à página estiver
acontecendo oriundo de uma requisição POST.

9. Refaça o exercício 2 dessa lista, mas dessa vez receba os dados dos quatro produtos (nome + quantidade)
de um formulário HTML.
Depois, FUP em PHP que:
a) Construa um array associativo com os dados recebidos do formulário (nome do produto como chave,
quantidade como valor);
b) Mostre os mesmos dados requeridos no exercício 2:
• Exiba o total de unidades vendidas;
• Mostre qual foi o produto mais vendido;
• Calcule e exiba a média de vendas por produto
c) Reflita: Seria possível que a quantidade de produtos fosse variável? Como?
Este é exatamente o desafio da Atividade Prática Supervisionada (APS) já disponível no site do
professor! Boa sorte!