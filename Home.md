# Astrocom wiki

### Coordinates transfer

Let's consider the celestial canonical orthonormal basis:

$$
R_0 = (\vec{\gamma},\vec{y}_0,\vec{N})
$$

where $\vec{\gamma}$ is the Vernal point, $\vec{N}$ the celestial North Pole and $\vec{y}_0$ completes the basis. We transfer to the intermediate basis:

$$
R_1 = (\vec{x}_1,\vec{y}_1,\vec{z}_1)
$$

by a rotation of the angle $\alpha$ (the Right Ascension) around the North Pole $\vec{N}$. Consequently:

$$
\begin{matrix}
\vec{x}_1 = \cos\alpha \vec{\gamma} + \sin\alpha \vec{y}_0 \cr
\vec{y}_1 = \cos\alpha \vec{y}_0 - \sin\alpha \vec{\gamma} \cr
\vec{z}_1 = \vec{N}
\end{matrix}
$$

Finally we transfer to the last basis:

$$
R_2 = (\vec{x}_2,\vec{y}_2,\vec{z}_2)
$$

by a rotation of the angle $\delta$ (the Declination) around the $\vec{y}_1$ axis. Consequently:

$$
\begin{matrix}
\vec{x}_2 = \cos\delta \vec{x}_1 + \sin\delta \vec{z}_1 = \cos\delta (\cos\alpha \vec{\gamma} + \sin\alpha \vec{y}_0) + \sin\delta \vec{N} \cr
\vec{y}_2 = \vec{y}_1 = \cos\alpha \vec{y}_0 - \sin\alpha \vec{\gamma} \cr
\vec{z}_2 = \cos\delta \vec{z}_1 - \sin\delta \vec{x}_1 = \cos\delta \vec{N} - \sin\delta (\cos\alpha \vec{\gamma} + \sin\alpha \vec{y}_0)
\end{matrix}
$$