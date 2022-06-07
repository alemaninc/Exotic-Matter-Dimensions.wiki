### To find the cost of a normal or dark axis at a given level, follow the following process:
* `let type = `the code of the axis you are calculating (eg. "X", "Y", "Dark T")
* `let basea = `amount of the axis you have
* `let a = basea`
* `let scale2power = `percentage under the "Axis Superscaling" or "Dark Axis Superscaling" section of hidden stats as an ordinary number`
* `if type=="S" OR type=="Dark S": scale2power = scale2power * 5`
* `let scale2start = `value visible under the "Axis Superscaling" or "Dark Axis Scaling" section of hidden stats
* `let scale1power = `percentage under the "Axis Scaling" or "Axis Superscaling" section of hidden stats as an ordinary number
* `if type=="Dark S": scale1power = scale1power * 2`
* `let scale1start = `value visible under the "Axis Scaling" or "Axis Scaling" section of hidden stats`
* `if a > scale2start: a = scale2start^((log(a)/log(scale2start))^(scale2power+1)-log(scale2power+1))+scale2start*(1-1/(scale2power+1))`
* `if a > scale1start: a = scale1start/(scale1power+1)*(scale1power+(a/scale1start)**(scale1power+1))`

* `if type="X": cost = 5*6^a`
* `if type="Y": cost = 100*sqrt(5/3)^basea*sqrt(4/3)^a^2`
* `if type="Z": cost = 1e6*10^a^1.379654224`
* `if type="W": cost = 37494710*10^((a+0.5)^2/2)`
* `if type="V": cost = 1e20*10^a`
* `if type="U": cost = 1e100*10^a^1.5`
* `if type="T": cost = 1e160*1e10^a`
* `if type="S": cost = 1.7977e308^1.25^a`
* `if type="Dark X": cost = 10*10^a^1.2`
* `if type="Dark Y": cost = 100*100^a`
* `if type="Dark Z": cost = 1e10*10^a`
* `if type="Dark W": cost = 1e15*10^a^1.5`
* `if type="Dark V": cost = 1e30*10^a^1.25`
* `if type="Dark U": cost = 1e45*10^a^2`
* `if type="Dark T": cost = 1e100*10000^a`
* `if type="Dark S": cost = 1.7977e308^1.2^a`

* `let div = `end result of the divisor table in "Axis Cost Reduction" or "Dark Axis Cost Reduction" (or 1 if such a table cannot be found)`
* `let exp = `end result of the exponent table in "Axis Cost Reduction" or "Dark Axis Cost Reduction" (or 1 if such a table cannot be found)`
* `let sb5 = `value of Stardust Boost 5 (or 1 if it is not unlocked)`
* `cost = cost / div`
* `if type="Dark X": cost / sb5 ^ basea`
* `cost = cost ^ exp`

* `return cost`