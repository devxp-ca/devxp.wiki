Curious about using the DevXP Platform? This page should give you a good idea of how to get started. For more detailed information on how to configure settings in DevXP's tool manager, please visit the [Tool Manager Configuration](https://github.com/devxp-ca/devxp/wiki/Tool-Manager-Configuration) page of the wiki.

If you are tired of reading and would rather see the tool in action, take a look at this demo video. Otherwise, read on!

[<img src="https://user-images.githubusercontent.com/43152879/163626316-90717c17-e21f-450e-852d-ab28126b54c8.png" width="500" />](https://drive.google.com/file/d/1H_F8_e-6ZiGtTncqqFqk2Mcpewb5uYyJ/view?usp=sharing)

# Meet Dave
I would like you to meet Dave (you can find Dave's persona document [here](https://github.com/devxp-ca/devxp/blob/main/resources/personas/Dave_Persona.pdf)). Dave has been tasked with building his team's Terraform configuration so they can migrate their cloud infrastructure workflow.

Dave's requirements are:
* 4 EC2 medium instances running Linux
* Two S3 buckets
* One DynamoDB Database with a userID key
* All resources inside a VPC and able to communicate with one another

All of this can be accomplished in minutes using DevXP, but first, Dave just wants to get something working before committing to using DevXP for the rest of his requirements...

If you want to follow along with Dave, there are a few [prerequisites](https://github.com/devxp-ca/devxp/wiki/Tool-Manager-Configuration#prerequisites) you will need to take care of first.

<details open="">
<summary>First, Dave will sign in to DevXP via GitHub OAuth to authenticate the app to communicate with his repositories. (Click to close screenshots)</summary>
<br/>
<img width="931" alt="landingPage" src="https://user-images.githubusercontent.com/43152879/163634126-0e963231-7524-4a8c-a022-17aebc927897.png">
<img width="320" alt="oauth" src="https://user-images.githubusercontent.com/43152879/163634020-b958595f-5be0-4ef2-998a-b839938b0e27.PNG">

DevXP only uses these privileges to display your repos, and create a **temporary** branch in the repositories you choose to submit changes to when using DevXP. 
</details>

<details>
<summary>The previous step will bring Dave to the Tool Manager page, where he can select the tool he would like to configure.</summary>
<br/>
<img width="946" alt="ToolManager" src="https://user-images.githubusercontent.com/43152879/163648305-c3b252c4-a7cf-4df6-b7b3-852092100f2a.png">
<br/>
Right now, DevXP only supports Terraform, but we plan to add more tools (reach out to us if you have a suggestion).

Thankfully, that is what Dave is here for, so he clicks on the Terraform tool card.
</details>


<details>
<summary>Dave can then create and configure different options he needs for his infrastructure.</summary>
<br/>
  1. He begins by selecting a repository to configure.

  2. He then chooses his provider, in this case AWS (Amazon).

  3. Finally, he can select the big plus button to add a new resource.
<br/>
<img width="956" alt="terraformManager" src="https://user-images.githubusercontent.com/43152879/163649498-d574f737-931a-49bc-b9aa-a640f9db082b.png">
</details>

<details>
<summary>Dave is then presented with a list of AWS resources and some information about them.</summary>
<br/>
So he clicks on the "Virtual Machine" option, which he sees will create an EC2 instance.

<br/>

![ResourceList](https://user-images.githubusercontent.com/43152879/163649848-53009891-5ebb-4ea7-9e7a-ed5056170609.png)
<br/>

Dave is given the choice to customize his resource or create a quick start version with default values. Dave decides to test out the quick start button, because Dave is just that kind of guy.
<br/>

![quickstart](https://user-images.githubusercontent.com/43152879/163650745-0991fc06-d167-463c-86f3-e022f641d62d.png)

</details>


<details>
<summary>After successfully creating a resource, Dave sees a new resource card appear in the Terraform Manager page.</summary>
<br/>

<img width="960" alt="newResourceCard" src="https://user-images.githubusercontent.com/43152879/163651181-c317a5b8-70cb-406a-95c8-907fbe7b7e8b.png">

<br/>

Dave decides he would actually like to configure the VM a bit more rather than using the default values, so he clicks on the resource card and is presented with a configuration menu where he can make the necessary modifications. In particular, he would like to have 4 EC2 instances, so he adjusts the number of instances accordingly.
<br/>

![configurationMenu](https://user-images.githubusercontent.com/43152879/163651409-c2eca798-2655-4552-90af-46176125310c.png)

<br/>

After saving the changes, Dave sees 4 resource cards! Pretty cool eh?

<br/>

![multipleInstances](https://user-images.githubusercontent.com/43152879/163651522-c56a2867-50a2-4465-8f8a-030fbd78767c.png)

</details>


<details>
<summary>Dave is a curious guy, and he notices a small arrow on the right side of the page.</summary>
<br/>

<img width="958" alt="livePreviewArrow" src="https://user-images.githubusercontent.com/43152879/163651617-eaccd18c-011d-43f0-bfb7-55aeddf127ba.png">

<br/>


Naturally, he clicks it...

<br/>

![livePreview](https://user-images.githubusercontent.com/43152879/163651722-5d30096f-d724-4dd7-a54d-58b2d0b9a96d.png)

<br/>

Woah, a live preview of the Terraform configuration file! This is what will be committed to a temporary branch on Dave's repository.

</details>

<details>
<summary>Though he doesn't have all his resources configured, Dave just wants to make sure DevXP can create something that will work for him, so he decides it's time to create a pull request with his configuration details.</summary>
<br/>

<img width="956" alt="createPR" src="https://user-images.githubusercontent.com/43152879/163652124-b250751f-a9d0-4747-8126-29c22689cd20.png">

<br/>

Dave clicks the button and waits for the changes to be pushed to his repository...

<br/>

![image](https://user-images.githubusercontent.com/43152879/163652242-9efb61c2-fd08-4aa0-9699-2ae00fa90e2f.png)
<br/>

HURRAY! Dave did it, we knew he could. And look at that, DevXP even gives him his next couple steps to get those servers up and running.

Dave wishes everything could be this easy. 😄 🥳 🚀 😎 
</details>

Now you are probably tired of hearing about all the fun Dave is having with DevXP, so why don't you leave this page and start using it yourself! Find the tool [here](https://devxp.ca/). Have fun!