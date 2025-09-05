# Debugging Issues in Kubernetes

For your application to run properly, it is important to have the right diagnostic tools to address any issue that occurs. Kubernetes, also known as k8s, provides several operations to help you monitor, track, and correct issues within the container files. This operation is known as Debugging.

The debugging operation involves identifying where an issue is occurring and how to access the specific content that needs to be corrected. Kubernetes provides a series of commands that list the status of each pod, the logs of the containers within those pods, and tools to edit the affected containers.

## Using the Kubernetes Command Line Tool

The commands for debugging are executed using the Command Line Interface (CLI) on your machine. Additionally, Kubernetes commands require using the Kubernetes command line tool `kubectl`. This tool commmunicates with the Kubernetes API server. You need to install this tool before using any of the commands. For installation instructions, see [Installing kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl).

## Searching for bugs in the container files

Once `kubectl` is installed, use the following commands to view the status of the files within the pods and containers of your application.

- `kubectl get pods` - This command provides a list of all available pods and their current status. When using this command, specify the `namespace` of the pod you want to view. If no `namespace` is assigned to the pod, a default one is used. For more information on Namespaces, see [Namespaces Walkthrough](https://kubernetes.io/docs/tutorials/cluster-management/namespaces-walkthrough/).

```shell
kubectl get pods --namespace 
```

- `kubectl logs` -  This command retrieves the container logs within a specific pod. When running this command, you can either specify the name of a specific container or get the logs from all containers within the pod. For more information on logs, see [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/).

```shell
kubectl logs [-f] [-p] (POD | TYPE/NAME) [-c CONTAINER] 
```

## Fixing bugs in the container files

Once the affected files are found, use the following commands to fix the bugs found in the container files.

- `kubectl exec` -  This command executes an action within a specified container. This is used to debug a container from the inside or to explore the environment of the container itself. Some of the actions you can execute include `--as string`, `--disable-compression`, and `--request-timeout string`. For more information on actions that can be executed using this command, see [kubectl exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/).

```shell
kubectl exec (POD | TYPE/NAME) [-c CONTAINER] [flags] -- COMMAND [args...] 
```

- `kubectl debug` - This command provides automation for common debugging tasks. It creates a clone of a pod that does not terminate if an error is experienced inside the container. Some of the available actions are `--arguments-only`, `--keep-labels`, and `--target string`. For more information on using the debug command, see [kubectl debug](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/).

```shell
kubectl debug (POD | TYPE[[.VERSION].GROUP]/NAME) [ -- COMMAND [args...] ]
```

After debugging the files within your containers and pods, test the application to ensure that it is running properly.



# References

- [Getting Started](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#)

- [What is Kubernetes](https://kubernetes.io/docs/concepts/overview/)
