Welcome to the Scilab wiki!
function y = func(x)
    y = x**2 - 
endfunction

function [a,b,c] = func3arg (x,y,z)
    a = func (x);
    b = func (y);
    c = func(func(z));
endfunction;




clear
clc

// Else e IF

// y = 1, x = 2;
// 
//if ( x == y ) then
//     disp  ('O valor de x é igual ao valor de y');
//elseif x > y
//    disp('O valor de x é diferente do valor de y');
//else
//    disp ('O valor de x é menor que o o valor de y);
//end

clear
clc
// While

//cont = 0;
//while cont~= 5
//    disp ('iteracao numero' + string(cont));
//    cont  = cont+ 1;
//end
//
//


//Itens 8 frames -  calcular a distância do centro ao objeto, os ângulos - métodos mínimos quadrados - implementar as linhas de códigos da ultima folha;