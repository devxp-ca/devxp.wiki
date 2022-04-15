Curious about using the DevXP Platform? This page should give you a good idea of how to get started. For more detailed information on how to configure settings in DevXP's tool manager, please visit the [Tool Manager Configuration](https://github.com/devxp-ca/devxp/wiki/Tool-Manager-Configuration) page of the wiki.

If you are tired of reading and would rather see the tool in action, take a look at this demo video. Otherwise, read on!

[<img src="https://user-images.githubusercontent.com/43152879/163626316-90717c17-e21f-450e-852d-ab28126b54c8.png" width="500" />](https://drive.google.com/file/d/1H_F8_e-6ZiGtTncqqFqk2Mcpewb5uYyJ/view?usp=sharing)

# Meet Dave
I would like you to meet Dave (you can find Dave's persona document [here](https://github.com/devxp-ca/devxp/blob/main/resources/personas/Dave_Persona.pdf)). Dave has been tasked with building his team's Terraform configuration so they can migrate their Cloud Infrastructure workflow.

If you want to follow along with Dave, there are a few [prerequisites](https://github.com/devxp-ca/devxp/wiki/Tool-Manager-Configuration#prerequisites) you will need to take care of first.

<details open="">
<summary>First, Dave will sign in to DevXP via GitHub OAuth to authenticate the app to communicate with his repositories.</summary>

<img width="720" alt="image" src="https://user-images.githubusercontent.com/19274822/157558838-f43aff1c-1db7-4ac8-b08c-62b412211fad.png"> 
<img width="287" alt="image" src="https://user-images.githubusercontent.com/19274822/157559077-de7101fa-bfa2-461b-a310-b6d0f97f4b6e.png">
</details>

<details>
<summary>Then, Dave will select the desired repository from the drop down. </summary>
<img width="200" alt="image" src="https://user-images.githubusercontent.com/19274822/157559609-034fbb14-4389-4a3c-ad51-dc04f6b53315.png">
<img width="200" alt="image" src="https://user-images.githubusercontent.com/19274822/157559672-8c90103f-efc8-435d-a8e3-37326811b988.png">

</details>


<details>
<summary>Dave can then create and configure different options he needs for his application. </summary>
He decides to start with their current AWS configuration and to move from there: (Note: instance names must only contain lower-case letters.)
<img width="403" alt="image" src="https://user-images.githubusercontent.com/19274822/157562369-635cdb44-060d-476d-8207-0d8ed02bfe62.png">

* 4 EC2 medium instances running Linux
* Two S3 buckets
* One DynamoDB Database using the userID as the table key

<img width="300" alt="image" src="https://user-images.githubusercontent.com/19274822/157562265-0709b7ae-e15d-4f75-8a4c-65554f312800.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/19274822/157562506-024b7554-2ef0-4d26-a7bf-3143fe65e1f7.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/19274822/157562556-085331c6-0ad5-4a72-8825-8def0cef2353.png">


</details>

<details>
<summary>The resulting configurations populate the screen and can be tweaked or removed individually.</summary>
<img width="1309" alt="image" src="https://user-images.githubusercontent.com/19274822/157562617-42ad64f7-0fcf-447a-9ab0-5045444e38cb.png">
</details>

<details>
<summary>Finally, Dave is happy with the configuration and commits the Terraform configuration file to his repository.</summary>
* Ensure any open instance configurations are either added or deleted.

<img width="1235" alt="image" src="https://user-images.githubusercontent.com/19274822/157562672-023e7881-7e18-4d98-a5a6-7fbe6fa33d20.png">
<img width="494" alt="image" src="https://user-images.githubusercontent.com/19274822/157562856-c242443b-909c-43c9-8c0e-6c6ea0dc902c.png">
<img width="409" alt="image" src="https://user-images.githubusercontent.com/19274822/157562890-49456a07-d9fd-4a6b-b632-057cf680cd79.png">
</details>

## Pull Request
Upon submitting the Terraform configuration to his GitHub Repository, Dave can navigate to this repository to finalize the Pull Request and merge the changes into his working branch.  He can then fetch the file via Git and run the Terraform file to spin up his desired cloud services.
<details>
<summary>Pull Request</summary>
* Navigate to the opened Pull Request in your chosen repository.

<img width="1440" alt="image" src="https://user-images.githubusercontent.com/19274822/157563344-eb446626-7d67-4cbf-969c-689fb8fe4299.png">
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/19274822/157563416-bc653023-aa5d-4100-8fb8-bba21b9cfef9.png">

* Typically, there will be no merge conflicts and the file can be merged automatically.  Otherwise, Dave should follow normal protocol for merging with his main branch.

<img width="1330" alt="image" src="https://user-images.githubusercontent.com/19274822/157563728-26a30c0c-2ac9-499f-bab4-cf86ea8910f6.png">
<img width="709" alt="image" src="https://user-images.githubusercontent.com/19274822/157563828-3d82b297-d089-4c22-bf95-028683df6371.png">
</details>

<details>
<summary>TODO: Running Terraform file to spin up Cloud services</summary>
</details>

## TODO: Troubleshooting