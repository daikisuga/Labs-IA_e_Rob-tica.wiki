[Código](https://github.com/daikisuga/Labs-IA_e_Rob-tica/blob/main/Logica1Ordem/swish.pl)  

## Relações:
```prolog
% Avó e Avô
avof(X, Y):- progenitor(Z, Y), progenitor(X, Z), sexo(X, feminino), not(X=Y).
avom(X, Y):- progenitor(Z, Y), progenitor(X, Z), sexo(X, masculino), not(X=Y).

% Tio e Tia
tio(X, Y):- progenitor(Z, Y), progenitor(P, Z), progenitor(P, X), sexo(X, masculino), not(X=Z), not(X= Y).
tia(X, Y):- progenitor(Z, Y), progenitor(P, Z), progenitor(P, X), sexo(X, feminino), not(X=Z), not(X= Y).

% Primo
primo(X, Y):- progenitor(T,Y), tio(T,X), sexo(X, masculino), not(X=Y).
primo(X, Y):- progenitor(T,Y), tia(T,X), sexo(X, masculino), not(X=Y).

% Prima
prima(X, Y):- progenitor(T,Y), tio(T,X), sexo(X, feminino), not(X=Y).
prima(X, Y):- progenitor(T,Y), tia(T,X), sexo(X, feminino), not(X=Y).

% Descendentes
descendente(X, Y):- progenitor(Y, X), not(Y=X).
descendente(X, Y):- progenitor(Y, A), descendente(X, A).

% Predecessores/ Ascendentes
ascendente(X, Y):- progenitor(X, Y), not(Y=X).
ascendente(X, Y):- progenitor(X, A), ascendente(A, Y).
```
