Welcome to the florin-matlab wiki!

function norm1(a,b);
x=-6:0.1:6;
y01=(1/sqrt(2*pi))*exp(-(x.^2)/2);
yab=(1/(b*sqrt(2*pi)))*exp(-((x-a).^2))/(2*b*b))));
plot(x,y01,'g.-',x,yab,'r.-');