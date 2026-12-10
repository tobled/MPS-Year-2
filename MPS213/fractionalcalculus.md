# Fractional Calculus Notes

This is likely scribble and not at all necessary but in the unlikely future condition of that I will have to explain this I will document it (10/12/2026 00:23)

![proofiwashere](./pic/fc.png)

## 1

Genuinely basing most of the info from:

[https://www.youtube.com/watch?v=2dwQUUDt5Is](What Lies Between a Function and Its Derivative? | Fractional Calculus - Morphocular)

Fractional calculus is a method of finding the interpolation between derivatives

```math
\left(\frac{d}{dx}\right)^{1/2}
```

Consider the half derivative of something, if applied twice then it must equal the same output as having derived over:

```math
\left(\frac{d}{dx}\right)^{1/2} \left(\frac{d}{dx}\right)^{1/2} y = \frac{d}{dx} y
```

## 2

Consider the opposite via integration, the same must be said where two half integrals will equal the same output as one full step integral

```math
_{1/2}\int ~_{1/2}\int x~dx~dx = \int x~dx
```

Introduce Cauchy formula for repeated integration:

```math
_{n}\int_{a}^{t} f(x)~dx^{n} = \frac{1}{(n-1)!} \int_{a}^{t} (t-x)^{n-1} f(x) ~dx
```

i.e., with 6x, integrated twice:

```math
_{2}\int_{0}^{t} 6x~dx^{2} = \frac{1}{(2-1)!} \int_{0}^{t} (t-x)^{2-1} 6x ~dx
```

```math
_{2}\int_{0}^{t} 6x~dx^{2} = \int_{0}^{t} (t-x) 6x ~dx = t^{3}
```

$x^{3}$ as expected

Now imagine for when n is a fraction i.e., n=1/2

```math
_{1/2}\int_{a}^{t} f(x)~dx^{n} = \frac{1}{(1/2-1)!} \int_{a}^{t} (t-x)^{1/2-1} f(x) ~dx
```

non int factorial is not good so swap to gamma function which accepts non int

```math
\Gamma(n) = (n-1)!
```

```math
_{1/2}\int_{a}^{t} f(x)~dx^{n} = \frac{1}{\Gamma(1/2)} \int_{a}^{t} (t-x)^{1/2-1} f(x) ~dx
```

Probably some big calculation to get to (accepting as fact for now)

```math
\Gamma(1/2) = \sqrt{\pi}
```

Try f(x)=2x

```math
_{1/2}\int_{0}^{t} 2x~dx^{1/2} = \frac{1}{\sqrt{\pi}} \int_{0}^{t} (t-x)^{-1/2} 2x ~dx = \frac{8}{3\sqrt{\pi}}t^{3/2}
```

swap t with x and replug

```math
_{1/2}\int_{0}^{t} \frac{8}{3\sqrt{\pi}}x^{3/2}~dx^{1/2} = \frac{1}{\sqrt{\pi}} \int_{0}^{t} (t-x)^{-1/2} \frac{8}{3\sqrt{\pi}}x^{3/2} ~dx = t^2
```

swap t with x

Actually applying n=1/2 twice works, very cool. Works also for other fractions

## 3

so in general Riemann-Liouville Fractional Integral is

```math
_{p}\int_{a}^{t} f(x)~dx^{p} = \frac{1}{\Gamma(p)} \int_{a}^{t} (t-x)^{p-1} f(x)~dx \qquad \text{where} \qquad ~_{p}\int ~_{q}\int f = ~_{p+q}\int f
```

Changing limits will absolutely change the integration constants and thus complexity, interpolation unchanged though

### 3.1

```math
\Gamma(1/2) = \sqrt{\pi}
```

Actually wasn't that big nor that complicated -> only true for positive n or (p in above case) as Gamma function is undefined for negative integers

![gammawithawesomewikipediascrollarrow](./pic/gamma.png)

## 3 again

Back on topic, turns out you cant use negative non int in RL as an inverse integral that calculates derivatives (??) can still side step problem of gamma parameter p > 0

If

```math
\frac{d}{dx}\frac{d}{dx} \int f(x)~dx = \frac{d}{dx} f(x)
```

then try this crazy bs where the order inside brackets is +1/2 but then the derivative is -1 so total is -1/2 eval

```math
\left(\frac{d}{dt}\right)^{1/2} f(t) = \frac{d}{dt} \left(~_{1/2}\int_{a}^{t} f(x)~dx^{1/2}\right)
```

crazy technology that keeps p>0

```math
\left(\frac{d}{dt}\right)^{1/2} f(t) = \frac{d}{dt} \left(\frac{1}{\Gamma(1/2)}\int_{a}^{t} (t-x)^{1/2 -1} f(x)~dx^{1/2}\right)
```

Put in the earlier ouput of $t^{2}$

```math
\left(\frac{d}{dt}\right)^{1/2} t^{2} = \frac{d}{dt} \left(\frac{1}{\Gamma(1/2)}\int_{0}^{t} (t-x)^{-1/2} ~x^{2}~dx^{1/2}\right)
```

```math
= \frac{d}{dt} \left(\frac{16}{15\sqrt{pi}}t^{5/2}\right) = \frac{8}{3\sqrt{\pi}}t^{3/2}
```

Actually magical

## 4

in general Riemann-Liouville Fractional Derivative

```math
_{a}D^{p}_{t} = \left(\frac{d}{dt}\right)^{p} f(t) = \left(\frac{d}{dt}\right)^{k} ~_{\alpha}\int_{a}^{t} f(x)~dx^{\alpha} \qquad \text{where} \qquad p+\alpha = \text{integer } k
```

a is the lower bound, p is the order

So piece-wise:

$$
~_{a}D^{p}_{t} = \begin{dcases}
  \left(\frac{d}{dt}\right)^{k} ~_{\alpha}\int_{a}^{t} f(x)~dx^{\alpha} & \text{if } p > 0 \\
  ~_{|p|}\int_{a}^{t} f(x)~dx^{p} & \text{if } p < 0
\end{dcases}

\qquad \text{where } p+\alpha = \text{integer } k
$$

it is so bizarre to me that its called the differintegral anyways, $~_{a}D^{p}_{t}$ is non-local and 'has memory' meaning that the surrounding function influences its derivative value. But actually they become local if the order $p$ is an integer gadzooks

So bizarre in fact that there is not one generally accepted interpretation of a fractional derivative
