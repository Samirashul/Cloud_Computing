Exercise 1

[!alt text](https://github.com/Samirashul/Cloud_Computing/blob/main/Lab_6_Homework/Lab_6_image_1.PNG)


[!alt text](https://github.com/Samirashul/Cloud_Computing/blob/main/Lab_6_Homework/Lab_6_image_2.PNG)


[!alt text](https://github.com/Samirashul/Cloud_Computing/blob/main/Lab_6_Homework/Lab_6_image_3.PNG)

Question:
Why does Kubernetes automatically create a new pod after one is deleted?

To maintain the number of replicas declared in the deployment plan

Exercise 2:


[!alt text](https://github.com/Samirashul/Cloud_Computing/blob/main/Lab_6_Homework/Lab_6_image_4.PNG)


[!alt text](https://github.com/Samirashul/Cloud_Computing/blob/main/Lab_6_Homework/Lab_6_image_5.PNG)

Exercise 3:

Could not re-create cluster due to quotas, will discuss in next lab

Exercise 4:

Scalability: Kubernetes scales horizontally automatically based on changing deployment plans, while swarm can scale groups on demand

Networking: Swarm has a single multi-host networking overlay, Kubernetes has a networking layer that spans all nodes and load balancers in the network

Load Balancing: Swarm comes with its own internal load balancer. Kubernetes has a single DNS address and can access individual processes via HTTP or API calls.

Ease of Setup: Docker swarm is easier.

Kubernetes declarative model vs swarm simple arch: Swarm ‘s nodes are all either workers or managers, whereas Kubernetes follows the setup defined in its deployment and service files.

Both Docker Swarm and Kubernetes have their pros and cons. While Kubernetes is the industry standard due to how well-tested it is and its self-healing nature, as well as how configurable it is, Docker Swarm is more useful for smaller projects that do not have experts in containerisation to monitor and maintain the kubernetes cluster. I would strongly recommend Kubernetes be used in cases where nodes and pods crashing is a common occurrence, as Kubernetes will spin up new resources to ensure that the deployment plan is followed at all times. However if the project is being run by a small team who want to just “plug and play” from their DockerHub, Swarm would be my recommendation. 

Rosen, C. (2025) 'Docker Swarm vs Kubernetes,' IBM, 22 July. https://www.ibm.com/think/topics/docker-swarm-vs-kubernetes (Accessed: November 12, 2025).

Walker, J. (2025) Docker Swarm vs. Kubernetes – Key Differences Explained. https://spacelift.io/blog/docker-swarm-vs-kubernetes. (Accessed: November 12, 2025).
Tutorial: Docker swarm — DCCN Docker Swarm Cluster 1.0.0 documentation (no date). https://dccn-docker-swarm.readthedocs.io/en/latest/tutorial/swarm.html. (Accessed: November 12, 2025).

Exercise 5:

Task 1: 


[!alt text](https://github.com/Samirashul/Cloud_Computing/blob/main/Lab_6_Homework/Lab_6_image_6.PNG)

0.52 * 24 = $12.48

Task 2:

Cannot run calculator due to issues mentioned in exercise 3

Task 3:

Turning off idle clusters

Establish an optimisation routine

Task 4:

DevOps teams can balance performance with sustainability by being mindful of the resources they use and optimising how they approach containerisation. By only keeping active what is necessary, and by routinely seeking ways to make their operations more efficient, they can keep both carbon footprints and financial costs low.

Exercise 6:

Task 1:
As part of their release process they include instructions to update the image the kubernetes cluster build from, then deploying to the kubernetes cluster.
Task 2-4:
Spotify began using Kubernetes in their production environments after their own containerisation system, an in-house tool called Helios, began being a much less efficient use of dev resources than adopting a third party system. Kubernetes attracted them due to its large community and greater array of features.
Spotify runs each of its features such as playlists and recommendations as its own container. To keep up with dynamic demand they spin up or shut down containers based on the demands of their users. They also do this to test updates on smaller groups of users first, and rolling back to previous versions if the new version requires fixing.
Spotify also runs their services on multiple cloud providers, ensuring that a service outage in one provider will not hamper their resources. They have also built on top kubernetes, creating products such as Slingshot, where a pull request will create a temporary staging environment to test out their feature.
Spotify has also automated their deployment to Kubernetes by storing the desired state of their cluster in a git file that gets modified and versioned/updated like any other file. When they are ready to deploy, they update the deployment and service file and tell Kubernetes the new image to use. 
techstrategy (2025) How Spotify uses containers and kubernetes to scale seamlessly. https://dev.to/techstrategy/how-spotify-uses-containers-kubernetes-to-scale-seamlessly-4j2j.

Spotify case study (2020). https://kubernetes.io/case-studies/spotify/.


