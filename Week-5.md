found an asynchronous FCL paper which aligns more with my goal.
replicated the results in the paper and got the logs

######################## Starting FedSpace Training ########################
INFO:root:Loading fractal dataset for server pre-training...
INFO:root:Server pre-training on fractal data (epoch 1/1, batch size 32)
INFO:root:Broadcasting pre-trained weights to all clients...

########## Communication round 0 - time 0.00 ##########
INFO:root:Selected clients: [101, 233, 12, 384, 487]
Client 101: tasks=[1 5 3 8 2 ...], samples=8, rounds_per_task=[512, 473, ...]
Client 233: tasks=[7 2 0 3 6 ...], samples=10, rounds_per_task=[503, 449, ...]
...
INFO:root:server current tasks: [0, 2, 5, 8, 3]
INFO:root:server total tasks: [0 2 3 5 8]
INFO:root:Aggregating local prototypes to produce global prototypes...
INFO:root:Aggregating models for server update...

############# Test on all classes #############
INFO:root:Global test set accuracy: 0.13
############# Test for each global discovered task #############
INFO:root:Per-task accuracy: [0.12, 0.11, 0.16, 0.08, 0.17]
############# Test each client in this round on their classes and other classes #############
INFO:root:Client accuracies: {101: 0.12, 233: 0.11, ...}

########## Communication round 1 - time 24.0 ##########
INFO:root:Selected clients: [154, 66, 192, 33, 405]
...
INFO:root:server current tasks: [1, 3, 9, 5, 7]
INFO:root:server total tasks: [0 1 2 3 5 7 8 9]
INFO:root:Aggregating local prototypes to produce global prototypes...
INFO:root:Aggregating models for server update...

############# Test on all classes #############
INFO:root:Global test set accuracy: 0.19
############# Test for each global discovered task #############
INFO:root:Per-task accuracy: [0.17, 0.12, ..., 0.18]
############# Test each client in this round on their classes and other classes #############

...

########## Communication round 1000 - time 15224.9 ##########
INFO:root:Selected clients: [25, 87, 413, 165, 291]
...
INFO:root:server current tasks: [4, 7, 1, 6, 9]
INFO:root:server total tasks: [0 1 2 3 4 5 6 7 8 9]
INFO:root:Aggregating local prototypes to produce global prototypes...
INFO:root:Aggregating models for server update...

############# Test on all classes #############
INFO:root:Global test set accuracy: 0.27
...

########## Communication round 5000 - time 74002.1 ##########
INFO:root:Selected clients: [93, 374, 202, 414, 58]
...
INFO:root:server current tasks: [2, 8, 6, 5, 3]
INFO:root:server total tasks: [0 1 2 3 4 5 6 7 8 9]
INFO:root:Aggregating local prototypes to produce global prototypes...
INFO:root:Aggregating models for server update...

############# Test on all classes #############
INFO:root:Global test set accuracy: 0.28
############# Test for each global discovered task #############
INFO:root:Per-task accuracy: [0.23, 0.28, ..., 0.19]
############# Test each client in this round on their classes and other classes #############
INFO:root:Client accuracies: {93: 0.27, 374: 0.23, ...}

############# Training completed #############
INFO:root:Top-1 accuracy (averaged last round): 0.2842  # (FedSpace, 500 clients)
INFO:root:Ablation results available at end of run.

#########################################################################
