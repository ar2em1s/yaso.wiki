I'm benchmarking yaso on 5 Ruby versions and they are officially supported by the gem. Benchmarks are executed into Docker container, configuration you can find [here](https://github.com/Ar2emis/yaso/tree/master/docker) and [here](https://github.com/Ar2emis/yaso/blob/master/docker-compose.yml). Check "Run benchmarks" stage of the GithubActions to see the results:
* [2.5](https://github.com/Ar2emis/yaso/actions/runs/3083894223/jobs/4985389852)
* [2.6](https://github.com/Ar2emis/yaso/actions/runs/3083894223/jobs/4985389701)
* [2.7](https://github.com/Ar2emis/yaso/actions/runs/3083894223/jobs/4985389517)
* [3.0](https://github.com/Ar2emis/yaso/actions/runs/3083894223/jobs/4985389360)
* [3.1](https://github.com/Ar2emis/yaso/actions/runs/3083894223/jobs/4985389203)

Yaso is a lightweight tool, and it provides a significant difference in speed compared to its analogs. With Ruby language evolution and performance optimisation yaso almost gets to the speed limit that is set by pure ServiceObject pattern implementations. And it's one of the main targets of the gem. Your services will be **fast as \*uck** whenever you use yaso.
