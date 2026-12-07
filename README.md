# prolog-ucinanie
% 1
klasyfikuj(X, dodatnia):- X >= 0, !. 
klasyfikuj(X, zero):- X = 0.
klasyfikuj(X, ujemna):- X=< 0, !.

% 2
usun_pierwsze(_, [], []).
usun_pierwsze(X, [X|T], Wynik) :-
    !,
    Wynik = T.
usun_pierwsze(X, [H|T], [H|Wynik]) :-
    usun_pierwsze(X, T, Wynik).

    W = [b,a,c,a]

% drzewa 1 
statystyki_drzewa(stala(_),    0, 1).
statystyki_drzewa(zmienna(_),  0, 1).
statystyki_drzewa(plus(L, P),  O, Li) :- statystyki_poddrzew(L, P, O, Li).
statystyki_drzewa(minus(L, P), O, Li) :- statystyki_poddrzew(L, P, O, Li).
statystyki_drzewa(razy(L, P),  O, Li) :- statystyki_poddrzew(L, P, O, Li).
statystyki_drzewa(dziel(L, P), O, Li) :- statystyki_poddrzew(L, P, O, Li).

statystyki_poddrzew(L, P, Operatory, Liscie) :-
    statystyki_drzewa(L, OL, LL),
    statystyki_drzewa(P, OP, LP),
    Operatory is OL + OP + 1,       % +1 = biezacy wezel
    Liscie is LL + LP.

   O = 2, L = 3

% drzewa 2     
    oblicz(stala(N), _, W) :-
    number(N),
    W = N.
oblicz(zmienna(X), Srodowisko, W) :-
    memberchk(wartosc(X, V), Srodowisko),    % pierwsze wystapienie X
    W = V.
oblicz(plus(L, P),  S, W) :- oblicz_dwa(plus,  L, P, S, W).
oblicz(minus(L, P), S, W) :- oblicz_dwa(minus, L, P, S, W).
oblicz(razy(L, P),  S, W) :- oblicz_dwa(razy,  L, P, S, W).
oblicz(dziel(L, P), S, W) :- oblicz_dwa(dziel, L, P, S, W).

oblicz_dwa(Op, L, P, S, W) :-
    oblicz(L, S, A),
    oblicz(P, S, B),
    dzialanie(Op, A, B, W).

 % drzewa 3 
 zmienne_w_drzewie(Drzewo, Zmienne) :-
    zbierz_zmienne(Drzewo, [], Odwrocone),
    reverse(Odwrocone, Zmienne).

zbierz_zmienne(stala(_), A, A).
zbierz_zmienne(zmienna(X), A0, A) :-
    (   memberchk(X, A0)
    ->  A = A0
    ;   A = [X|A0]
    ).
zbierz_zmienne(plus(L, P),  A0, A) :- zbierz_poddrzewa(L, P, A0, A).
zbierz_zmienne(minus(L, P), A0, A) :- zbierz_poddrzewa(L, P, A0, A).
zbierz_zmienne(razy(L, P),  A0, A) :- zbierz_poddrzewa(L, P, A0, A).
zbierz_zmienne(dziel(L, P), A0, A) :- zbierz_poddrzewa(L, P, A0, A).

zbierz_poddrzewa(L, P, A0, A) :-
    zbierz_zmienne(L, A0, A1),
    zbierz_zmienne(P, A1, A).

  % Grafy
% 1
stopien_wyjsciowy(W, N) :-
    findall(Cel, krawedz(W, Cel), Cele),
    sort(Cele, Unikalne),
    length(Unikalne, N).

stopien_wejsciowy(W, N) :-
    findall(Zrodlo, krawedz(Zrodlo, W), Zrodla),
    sort(Zrodla, Unikalne),
    length(Unikalne, N).

  sciezka_prosta(Start, Cel, Trasa) :-
    droga(Start, Cel, [], [Start], Odwrocona),
    reverse(Odwrocona, Trasa).

droga(Cel, Cel, _, Odwiedzone, Odwiedzone).
droga(Wez, Cel, Zakazane, Odwiedzone, Trasa) :-
    Wez \== Cel,
    krawedz(Wez, Nast),
    \+ member(Nast, Zakazane),
    \+ member(Nast, Odwiedzone),
    droga(Nast, Cel, Zakazane, [Nast|Odwiedzone], Trasa).

   N = 1

   % 2
   sciezka_bez(Start, Cel, Zakazany, Trasa) :-
    Start \== Zakazany,
    Cel \== Zakazany,
    droga(Start, Cel, [Zakazany], [Start], Odwrocona),
    reverse(Odwrocona, Trasa).

  T = [a,b,d]

% 3 
sciezka_przez(Start, Cel, Posredni, Trasa) :-
    sciezka_prosta(Start, Cel, Trasa),
    memberchk(Posredni, Trasa).

  T = [a,b,c,d]

  
    
