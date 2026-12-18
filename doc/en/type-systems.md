## Typed CAS content ##

Early on in Statefuls development there was an idea to add type-inference and checking to the CAS content, both keyvals like the variables fields and shorter fragments. Trials have generated various ways of doing so but people may have different objectives on how a type system should work. Some people like to track domains and others just data-types and the syntax for declaring types they choose may vary. This is why Stateful does not force a single type system to the author and will not internally validate any content against any such system.

However, there is one place where things have "types" and that is in the definition of the state variables. Even there we do not enforce any type system to be used outside of two special cases, as long as one does not use those cases one can input anythign one wants into to the type fields in the definition. The special values for the type field are:

 - `scene` representing a variable with a string value that defines a name of a scene. Any state variable with this type will be presented as an option when selecting the transfer target in a PRT-node.
 - `[scene]` representing a variable that has a list of such string values. That list is considered as a stack and expectd to be used with Maximas `pop` and `push` functions. Variables with this type are also an option as a PRT-node tranfer targets, if selected there then a value will be popped from that stack and used as the target.

The editor that Stateful comes with does not check that state variables of those types only receive values that present names of scenes, nor will it check any other type constraints. So should you work with those you need to be careful with the values as trying to transfer into a non-existent scene will be a nasty runtime error.

Note that if your type system cannot deal with those chosen types for those two special cases, you can always simply not use those, one can directly set the `SCENE_NEXT` variable in a PRT in many ways and those special types are just a convenient short-hand for doing so.


### Why have a type system? ###

In the context of a Stateful question of large scale the author needs to be aware of what sorts of values go where, in particular when setting the state for other scenes. While it is perfectly possible to always look carefully at things, or simply remember everything, and thus pick the correct form of values, having the capability to declare what is being expected and then have tools that catch mismatched types can be helpful in catching issues early.

Basically, such a type system exists to help and it typically does it by running static analysis tracing values true the question with whatever pre-generated database of system function behaviours and what it can see from the question code. That tracing combined with some way of declaring expectations either by the system itself or by the author can catch unexpected values ending in the wrong places. Whether one simply tracks types in the sense of "you tried to push a list where a single integer was expected", actual values "a combination of random values might lead to a division by zero here" or something in between "the dimensions of these matrices are unsuitable for matrix multiplication" is largely dependent on the available tools and may require very different declarations.


### Seeing annotations ###

You may see annotations in the CAS-content, seeing something like `/* @assume k is Z+ | Q+; */` or `/* @expect ids is [Z]; */` in a question is perfectly normal. Either it is a sign of someone dreaming about a type system being in play, writing comments in a parseable way or someone actually using an editor that includes type checks. Either way you do not need to produce any such annotations to work with Stateful, unless you are using tooling that actually tracks types. Comment based annotations seem to currently be the leading way of doing this.


