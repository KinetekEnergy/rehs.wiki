# What is Singularity?

Singularity is a way to run **containers** on the HPC systems at UCSD. It's like Docker, but more optimized for HPC.

## What is Docker... and What is Singularity?

Still unsure? Don't worry!

A container is a tool used in software development. Often times, developers will run into the following scenario:

- A: "Hey! Here is my code! Try running it on your computer."
- B: "Sure thing. Hmm, it doesn't seem to work."
- A: "Well, it works on my machine."
- B: "Well, it doesn't work on mine."

A container solves that problem, aiming to get software to run reliably when moved between different computing environments. A container can be thought of as a moving box: you can put all of your code, libraries, dependencies, etc. into the box. When you want to move to a different computer, simply pick up the box and plop it down where you like. It doesn't matter what computer you're using, because everything that was in the box will still run inside the same box. And, the box keeps things clean so if you mess up something, it won't mess anything else up.

# Why Singularity?

We mentioned that Singularity is like Docker. So, why not use Docker? As mentioned before, it's more optimized for HPC systems. But it's more than that:
* Singularity is more secure for HPC systems since you don't need to be a trusted user to run your program. Having many trusted users can be bad since they could exploit their privileges and present security holes.
* Singularity works better for batch workflows.
* Singularity is better for parallel workflows on the HPC systems.

# Docker -> Singularity

Do you currently use Docker, but need to use Singularity? Don't worry! Singularity can automatically (for the most part) convert a Docker container into a Singularity one.

The following command can be used to:
* Build a container using a Singularity definition filed (Singularity's version of a Dockerfile)
* Download and assemble an existing Singularity container
* --> **Convert a container from one format to another (ex: Docker -> Singularity)** <--

```bash
singularity build <command> [command options]
```

# Further Reading

* [Singularity User Guide](https://docs.sylabs.io/guides/4.3/user-guide/)
* [Apptainer](https://apptainer.org/)
* [Naked Singularity](https://github.com/mkandes/naked-singularity)
* [Martin Kandes - Software Containers for Scientific and HPC](https://github.com/ciml-org/ciml-summer-institute-2025/blob/main/2.6_software_containers_for_scientific_and_hpc/essential-singularity.pdf)
