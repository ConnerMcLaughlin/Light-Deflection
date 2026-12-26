The classical Newtonian deflection angle is \(\thetThe classical Newtonian deflection angle is $`\theta_{\text{Newton}} = \frac{2GM}{c^2 b}`$ ($`\approx 0.875^{\prime \prime }`$), while Einstein's general relativistic defl noection angle is $`\theta_{\text{GR}} = \frac{4GM}{c^2 b}`$ ($`\approx 1.75^{\prime \prime }`$). The factor-of-2 difference arises because Newtonian gravity only accounts for time-dilation effects (gravitational pull), whereas general relativity adds an equal contribution from spatial curvature.
1. Setup and Shared Variables
To calculate the deflection of a photon grazing the Sun, define the key physical constants and geometry:
• Path geometry: The light ray travels along the $`x`$-axis from $`-\infty `$ to $`+\infty `$, passing the Sun (mass $`M`$) at a closest-approach distance $`b`$ (the impact parameter) along the $`y`$-axis.
• Radial distance: At any horizontal coordinate $`x`$, the distance from the Sun's center to the photon is $`r = \sqrt{x^2 + b^2}`$.
• Physical constants: Gravitational constant $`G = 6.674 \times 10^{-11}\text{ m}^3\text{kg}^{-1}\text{s}^{-2}`$, solar mass $`M = 1.988 \times 10^{30}\text{ kg}`$, speed of light $`c = 2.998 \times 10^8\text{ m/s}`$, and solar radius $`b = R_\odot = 6.957 \times 10^8\text{ m}`$.
2. Step-by-Step Newtonian Derivation
In Newtonian mechanics (first calculated by Johann Georg von Soldner in 1801), light is modeled as a particle moving at speed $`c`$ under Newton's inverse-square law.
• Calculate the transverse gravitational acceleration ($`a_{y}`$). Only the force component perpendicular to the path ($`y`$-direction) bends the trajectory:
$`a_{y}=-\frac{GM}{r^{2}}\sin \phi =-\frac{GM}{r^{2}}\left(\frac{b}{r}\right)=-\frac{GMb}{(x^{2}+b^{2})^{3/2}}`$
• Integrate over time to find total transverse velocity ($`\Delta v_y`$). Using the weak-field approximation ($`dx \approx c \, dt`$, so $`dt = dx/c`$), sum the sideways pull along the entire path:
$`\Delta v_{y}=\int _{-\infty }^{\infty }a_{y}\,dt=-\frac{GMb}{c}\int _{-\infty }^{\infty }\frac{dx}{(x^{2}+b^{2})^{3/2}}`$
• Evaluate the standard integral. Since $`\int_{-\infty}^{\infty} \frac{dx}{(x^2 + b^2)^{3/2}} = \frac{2}{b^2}`$, simplify the expression:
$`\Delta v_{y}=-\frac{GMb}{c}\left(\frac{2}{b^{2}}\right)=-\frac{2GM}{cb}`$
• Convert velocity change into a deflection angle ($`\theta _{\text{Newton}}`$). For a small angle, $`\theta \approx \frac{\vert{}\Delta v_y\vert{}}{c}`$:
$`\theta _{\text{Newton}}=\frac{2GM}{c^{2}b}`$
3. Step-by-Step General Relativistic Derivation
In general relativity, light follows a null geodesic ($`ds^2 = 0`$) through curved spacetime described by the weak-field Schwarzschild metric.
• Write the weak-field metric. For a weak gravitational potential $`\Phi = -\frac{GM}{r}`$ (where $`\frac{\vert{}\Phi\vert{}}{c^2} \ll 1`$), both time and space distort by equal amounts:
$`ds^{2}\approx -\left(1+\frac{2\Phi }{c^{2}}\right)c^{2}dt^{2}+\left(1-\frac{2\Phi }{c^{2}}\right)(dx^{2}+dy^{2}+dz^{2})`$
• Find the effective refractive index ($`n`$) of spacetime. Set $`ds^2 = 0`$ for light and solve for the coordinate speed $`v = \sqrt{(dx^2+dy^2+dz^2)/dt^2}`$:
$`v\approx c\left(1+\frac{2\Phi }{c^{2}}\right)\implies n(r)=\frac{c}{v}\approx 1-\frac{2\Phi }{c^{2}}=1+\frac{2GM}{c^{2}r}`$
(Note: Half of that $`\frac{2GM}{c^{2}r}`$ term comes from the $`dt^{2}`$ time component, and the other half comes from the $`dx^{2}`$ spatial component.)
• Apply Fermat's principle (wavefront bending). A light wave bends toward regions of higher refractive index according to the transverse gradient $`\frac{\partial n}{\partial y}`$:
$`\frac{d\theta }{dx}=-\frac{\partial n}{\partial y}=-\frac{\partial }{\partial y}\left(1+\frac{2GM}{c^{2}\sqrt{x^{2}+y^{2}}}\right)\Bigg|{}_{y=b}=\frac{2GMb}{c^{2}(x^{2}+b^{2})^{3/2}}`$
• Integrate along the path to find total bending ($`\theta _{\text{GR}}`$). Integrating from $`x = -\infty`$ to $`+\infty `$ yields twice the Newtonian result:
$`\theta _{\text{GR}}=\frac{2GMb}{c^{2}}\int _{-\infty }^{\infty }\frac{dx}{(x^{2}+b^{2})^{3/2}}=\frac{2GMb}{c^{2}}\left(\frac{2}{b^{2}}\right)=\frac{4GM}{c^{2}b}`$
4. Side-by-Side Comparison & Numerical Plug-In
Plugging in solar values ($`b = R_\odot`$) and converting radians to arcseconds ($`\text{1 rad} \approx 206,265''`$) shows the exact doubling tested in 1919:
FeatureNewtonian FormulaGeneral Relativity FormulaGoverning Equation$`\theta_{\text{Newton}} = \frac{2GM}{c^2 b}`$$`\theta_{\text{GR}} = \frac{4GM}{c^2 b}`$Physical CauseGravitational attraction (time-time metric $`g_{00}`$ only)Time-time metric ($`g_{00}`$) plus spatial curvature ($`g_{rr}`$)Result in Radians$`4.245 \times 10^{-6}\text{ rad}`$$`8.490 \times 10^{-6}\text{ rad}`$Result in Arcseconds$`0.8756^{\prime \prime }`$$`1.7512^{\prime \prime }`$
If you'd like to explore further, we can look at:
How Einstein's 1911 paper originally got the $`0.875^{\prime \prime }`$ value before he completed his field equations in 1915How Eddington and Dyson converted these arcsecond shifts into millimeter measurements on their photographic platesHow modern PPN (Parameterized Post-Newtonian) formalism uses a parameter $`\gamma `$ to test this exact factor of 2 today
