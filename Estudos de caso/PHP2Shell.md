# PHP2Shell TryHackMe Writeup 
Esse é um documento feito em cima do laboratorio [PHP2Shell no TryHackMe](https://tryhackme.com/room/cvephp2shell), com o intuito de explicar a vulnerabilidade e mostrar casos reais onde foi aplicado.

## Introdução
 É uma vulnerabilidade que foi descoberta em 21/10/2026 onde permite o atacante executar comandos no terminal do servidor sem autenticação prévia apenas utilizando de requisições HTTP.
  Utiliza de duas CVE's, **CVE-2026-109618** e **CVE-2026-109619** que foram encontradas por alguns modelos de IA conhecidos e reportados para a equipe de segurança do PHP.

## Entendendo a funcionalidade
Uma frase que eu achei muito boa desse laboratorio é **"toda vulnerabilidade é encontrada em algo que foi feito para ser util"**, então esse tópico comenta sobre como a funcionalidade funciona para depois entendermos onde a vulnerabilidade é aplicada.
  Quando o client side manda um arquivo muito grande para o servidor, o servidor não tem como ver em tempo real quanto do upload foi feito, então informações sobre nome, tamanho total e quanto já foi recebido são armazenados em um local chamado `$_SESSION`. Depois disso, pode ser feito uma segunda requisição para pegar essas informações e ver o progresso do upload.
  
   

