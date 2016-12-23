# Numbo 

Numbo is the name given by [Daniel Defay](Daniel Defay) of his implementation of "Le compte est bon" (French) or "The total is right". There is actually an Australian game show called "[Letters and Numbers](https://en.wikipedia.org/wiki/Letters_and_Numbers)" that has perhaps a better example. 

## Example
An example problem to solve would be:
TARGET: 114
BRICKS: 20 12 11 7 6 1

One solution to this is:
* Multiply 20 by 6 to obtain 120
* Subtract 1 from 7 to obtain 6
* Subtract that 6 from the 120 to get 114

## Implementation
The implementation is made up of a "[Permanent Network](PNET)" (PNET), the "[Cytoplasm](Cytoplasm)" or working memory and a [Code Rack](Coderack) filled with [Codelets](codelet). These are all common elements of the "FARG" architecture. 

In the case of Numbo, the PNet contains very basic mathematics "facts" that a normal person would be expected to have readily at hand. For example, "_2+2=5_" but not "_53+8=61_". The PNet also contains the *idea* of _addition_,_subtraction_,_multiplication_ which can be "activated". Finally, certain values are considered "similar" to each other, primarily by being close to one another in value. "5" is considered close to "6".

The _Cytoplasm_ contains information about the "target" (e.g. 114) and the "bricks" (e.g. 20,12,11,7,6,1) as well as intermediate "blocks" that have been created (e.g. "120=20x6"). Additionally, when a block is created it may lead to the creation of "secondary targets" which help guide the search. For example, when the "120" is created, the system will create "6" as a _secondary target_. This does not directly do anything other than put some weight onto the creation of additional blocks which are "similar" to the value of 6.  

The _Codelets_ are responsible for actually doing the work of creating blocks, performing math operations (when necessary), comparing targets, finding similarities, etc. In essence, all of the work is done by bits of logic which do a single small thing which is part of a bigger picture. However the sort of "big insight" is that these codelets are _competing_ in a probabilistic manner to get executed. 

The "goal" of "create the number 120 by executing 20 and 6" would never explicitly exist. Rather, it would come about as something along the lines of:

* Hey, it seems right now that we want to make something around 100
* One way of doing that seems to be multiplying 20 x 5
* Cytoplasm, is there anything like a 20 and a 5 you have?
* Ah, looks like there is a 20 and a 6, which is pretty close to 5
* If it seems reasonable, let's multiply the 20 by the 6 to get 120
* Cytoplasm, can you create a block called "120" using the bricks "20" and "6"? 

While this is all happening, there may be a codelet that runs that ends up using the "6" for some other purpose, which will prevent the rest from operating. 

So it's both "random" and "targeted" and it's glorious. 

Here is a visualization of one run of the program solving the very simple problem of "10:2,3,5"

![cytoplasm action](https://files.slack.com/files-pri/T2FHVBD52-F3HGBGSU8/cytoplasm.gif?pub_secret=3dedefe829)

And here is a visualization of the [PNet](PNET) activation at the same time. Note that this is not the entire PNet, but only those portions that activate. 

![pnet activation](https://files.slack.com/files-pri/T2FHVBD52-F3J9ZA6TE/network.gif?pub_secret=aeb647d597)