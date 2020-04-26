This page will discuss cases where loops can be avoided, so that resulting code is faster.

Let us, as an example, create short code for finding distance from a point on XY plane to any other point on that plane.

`x=linspace(-1,1,1000);`

`y=linspace(-1,1,1000);`

`[X Y] = meshgrid(x,y); % creating 2 matrices with X and Y coordinates`

Now we pick pair (x,y) of random coordinates between -1..1

`P=rand(1,2)*2-1`

Now lets find the distance from this point P to any point on our XY grid:

## Vectorized way (no loops)

`tic`

`Rx=X-P(1);`

`Ry=Y-P(2);`

`R=sqrt(Rx.^2+Ry.^2);`

`toc`

`% Lets plot the distance plot`

`contourf(X,Y,R);`

`daspect([1 1 1]); % preserving aspect ratio of the plot`



Here we avoided creating two folded-in loops for the same task, which can be less efficient.

## Long and slow way (with loops)
`tic`

`[rows cols]=size(X);`

`for i=1:rows`

`    for j=1:cols`

`        Rx=X(i,j)-P(1);`

`        Ry=Y(i,j)-P(2);`

`        R(i,j)=Rx^2+Ry^2; % Rx and Ry are scalars here`

`    end`

`end`

`toc`


Vectorized version is approximately 10 times faster