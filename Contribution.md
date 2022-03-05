Currently, our project is still volatile, constantly changing every day. That being said, If you are willing to contribute to this project, please follow these steps to minimize friction. 

1. Open the issue regarding what you wish to add or change. This is done to see if we already have something in the works.
   1. Upon doing this, if it is deemed needed, we will let you know which commit is current before you start.
2. After your work is done, feel free to open a pr merging into testing. This way we can make sure the feature will work with our project.
3. Once approved wit will merge through our QA stages, those being: 
    testing -> development -> staging -> main.
4. staging is where your change will stay the longest as we get everything together.

Thank-you in advance for your cooperation in this manner. 

# Workflow
The following is an outline of how our project's workflow is.

# Order
new branch -> testing -> development -> staging -> main 
first we create a new branch with the change we wish to make. we name the branch distinctly, this is to clearly mark what we are adding, removing, adjusting.
 
## testing
This branch is where the new branch will be merged. Here everything is up in the air and uncertain. 

## development
here we are certain we are going to use it but needs more refinement

## staging
In this stage the following things need to be done. 
  1. Edit the release.md file describing all changes 
  2. A pre-release needs to be made so that supporters can try the new adjustments.
  3. Developers need to sign off on the changes before it gets merged to main for a main release.
## tag naming scheme
 In pre-release stage it should increment by 0.0.1-beta. This is to notify that it is not ready for average users. 
 On main releases we increment by 0.1.0.