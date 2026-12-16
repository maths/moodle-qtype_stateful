## Activating the API

The API present in this folder is inactive by default, to make it functional you need:

 1. To have `stack` folder in paraller to `stateful`, like under `public/question/type/` in 
    Moodle.
 2. To have a valid `config.php` under `stack/api`, it is valid if you can serve 
    `stack/api/public` successfully as the document root of the server at some port, you do 
    not need to do so but it might be nice to have both Stateful and STACK APIs on the same
    server in different ports.
    Basically, if you can make the STACK-API work you can make the Stateful-API work as well.
    See the insturctions on the STACK-API side README, note that a Maxima server is basically
    necessary and some paths may be tricky to set.
 3. Set the enable variable in `config.php` in this directory.
 4. Set `question/type/stateful/api/public` as the document root of the server.

## Endpoints

The Stateful-API follows the general structure of the STACK-API, with some differences in test
handling and passing around of the context. It also includes a structural difference in the form
of the `/compile` endpoint. All other endpoints will do a subrequest to that endpoint to do
the common question compile and validation step, should one wish to improve performance one might
consider adding a caching logic in front of that endpoint.

All endpoints expect POST requests with content-type `application/json`, with a singular top level
object with the key `questionDefinition` containing the Moodle-XML form of the question, and
possible other options as well, and will return JSON unless otherwise stated. The JSON response is
a singular object with `stackversion` and `statefulversion` keys present.


### `/compile`

No other options, returns:

 - `compiled` with the contents of a `compiledCache` of equivalent Stateful question, useles 
   for the end-user or use in browsers, but for the ones doing the subrequests it is the key.
 - `errors` with a list of errors with path references.
 - `warnings` with a list of warnings with path references.


### `/render`

Optional options:

 - `seed` a specific seed, if this is not defined or is not a number will use `0` or the first
   seed from the list in the `questionDefinition` if such a list exists. Note that you may
   freely define any seed and this won't check if it passess any tests.
 - `state` a dictionary of state-variable values keyed by the variable name. Should this be
   missing the question will start from the initial scene and generate default values, should
   this be incomplete, i.e., no values for some variables will use the defaults for them, should 
   there be any extraneous keys present they will be ignored. Should a value not be a parseable
   Maxima-code fragment of a singular statement it will lead to an error.
 - `inputs` a dictionary of values for the input fields defined by an previous render. This 
   would validate the inputs and provide the validation messages along the output. To "check" 
   one needs to use a different interface. If not present then no input.
 - `lang` a lang-code string that will be used for any selection of localised content. If not defined will
   use `"en"`.
 - `readOnly` a boolean, default `false` controlling the presentation of the input fields.
 - `includeTests` a boolean, default `false` whether to evaluate all test-cases of this state and include
   them and their results.

Result:

 - `seed` the seed that was used.
 - `state` a dictionary of state-variable values, i.e., what came in and what was filled in.
 - `scenetext` a HTML string with various placeholders placed in the content.

.....


### `/grade` 

Options:
  
 - `inputs` the values for the inputs. Some might not be necessary, the response will tell if 
   critical ones are missing.
 - `seed` as in `/render`
 - `state` as in `/render`
 - `lang` as in `/render`

Result:

 - largely as in STACK-API, but should a state transfer happen there will be a next `state` defined.


### `/validate` 

Unlike in STACK-API will receive all inputs available and produce all possible validation messages
for them. This due to the way Stateful can combine multiple inputs into a single "validation box".
Options:
  
 - `inputs` the values for the inputs.
 - `seed` as in `/render`
 - `state` as in `/render`
 - `lang` as in `/render`


### `/download`

Like in STACK-API but requires the `state` to be defined.


### `/test`

Significantly different from STACK-API and will stream the output as JSONL as things progress.

In Stateful we test the question in a specific state by running all the testcases considered
active in that state. Some of the tests may trigger a state-transition, those new states are 
then added to the set of states to check.

During the execution, every state + seed combination given is rendered and tested, the render
and test results are outputted as a JSONL item. This continues untill a limit has been reached,
once that limit has been reached a separate end item will be sent as JSONL object and
that object will list the states which were not tested due to the limit, i.e., the ones that
were generated by the tests, that list may very well be empty, signaling that there are no more
test transitions reaching further than the limit from the initial positions.

Takes in:

 - `questionDefinition` as normal.
 - `lang` as in `/render`
 - `initialStates` as a list of objects defining the states and seeds from which the iteration 
   starts, e.g., `[[1,{'SCENE_CURRENT'...}], [2,{}], ...]`. Should the state not be defined, 
   it will start from the initial scene of the question.
 - `depthLimit` (default 5) how many transitions deep does the iteration continue during this
   request. Do not set this too high in a highly branching graph or a graph with loops and no
   test conditions stopping testing after N:th loop. If set to a negative value there is no
   limit.
 - `stateLimit` (default -1) how many state+seed combinations to check in this request, 
   the alternative operation mode. In this mode the end message will contain any combinations 
   that were not tested, both from the input set and from the generated new states. If set to
   a negative value there is no limit.

It is an error to call this API with both limits set negative, both can however be defined at
the same time and execution will continue untill either limit has been reached.

Note that the render result is essenttialy the result of `/render` and can be used as a preview
should one try to generate a slideshow of states reached from some intial state by test inputs,
if one stores that result there is no need to render again.