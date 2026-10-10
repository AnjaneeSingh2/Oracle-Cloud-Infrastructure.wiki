Phase 1 - Create ExpressRoute in Azure

Create compartment in Azure.

* We need to create Parent and Sub-Compartment, In Azure parent compartment is called subscription and Sub-Compartments are called Resource Group.

<img width="1892" height="1032" alt="image" src="https://github.com/user-attachments/assets/9be4da12-efbf-495c-a6e6-562b1d4df1f2" />
<img width="1905" height="1021" alt="image" src="https://github.com/user-attachments/assets/5f66ae6a-a073-4484-a1fa-5b7400875a27" />
<img width="1902" height="1031" alt="image" src="https://github.com/user-attachments/assets/9a744f98-ea40-4ebd-9911-fceb352b31f8" />
<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/10c4350a-0dc9-43b5-adbe-f4d710da9f93" />
<img width="1905" height="1031" alt="image" src="https://github.com/user-attachments/assets/5671bfd3-2a5a-4ea2-b775-eb60a921783e" />

Let's Create Vnet (Network) in Azure

<img width="1911" height="1027" alt="image" src="https://github.com/user-attachments/assets/f44a41d5-c5eb-4e15-8e31-d7256d5e7019" />
<img width="1912" height="1031" alt="image" src="https://github.com/user-attachments/assets/fccd7b9b-b033-4f48-9085-a96009456741" />
<img width="1901" height="1027" alt="image" src="https://github.com/user-attachments/assets/4e206168-fc30-4c6e-9e79-f57af2e1dd49" />

Create one more subnet which will be dedicated for gateways which is called Virtual Network Gateway

<img width="1911" height="1022" alt="image" src="https://github.com/user-attachments/assets/1dbc6cc1-baba-491b-86da-a3bcc818bfbc" />
<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/2003525f-5a9f-461c-89a2-fbee1905c45c" />
<img width="1907" height="1025" alt="image" src="https://github.com/user-attachments/assets/36add094-9aa0-40ae-812d-9f12763f528b" />
<img width="1906" height="1036" alt="image" src="https://github.com/user-attachments/assets/55f8b3ca-6af3-4127-a2c7-a0bd68deac86" />
<img width="1907" height="1030" alt="image" src="https://github.com/user-attachments/assets/02d3839a-8e7a-4094-b9fb-006d5cc94b9c" />

Let's create a gateway similar to DRG in OCI for which we created a separate subnet above mentioned

<img width="1912" height="1035" alt="image" src="https://github.com/user-attachments/assets/6fb04fe1-9aeb-4705-a0b9-79357cae6c1c" />
<img width="1197" height="965" alt="image" src="https://github.com/user-attachments/assets/d8e3dfef-6283-4561-a7dd-843bf59cebfb" />
<img width="1905" height="1036" alt="image" src="https://github.com/user-attachments/assets/54f37609-a45e-4d30-8065-181404538967" />

In OCI it's Fast Connect and in Azure it's ExpressRoute 

<img width="1907" height="1027" alt="image" src="https://github.com/user-attachments/assets/4c8a2cb2-9a8d-42e5-a239-fcd4fcc6a3fc" />
<img width="1912" height="1032" alt="image" src="https://github.com/user-attachments/assets/ae1ef29f-f2d1-4ed6-a751-27c57ad27f10" />
<img width="1907" height="1037" alt="image" src="https://github.com/user-attachments/assets/cdb2a7a7-1a33-4d87-9cbf-abf56dd9bb4f" />

Let's create ExpressRoute similar to Fast Connect in OCI

<img width="1907" height="1027" alt="image" src="https://github.com/user-attachments/assets/6d820039-7ad4-45b4-a382-936e74aac599" />
<img width="1912" height="962" alt="image" src="https://github.com/user-attachments/assets/679f1414-32c8-4e41-ad96-860efc6286a9" />
<img width="1902" height="967" alt="image" src="https://github.com/user-attachments/assets/b3055e78-8534-452f-8a2e-daa348b51020" />
<img width="1907" height="1012" alt="image" src="https://github.com/user-attachments/assets/353e47b3-1f5c-4cb6-843f-47a05491500d" />
<img width="1891" height="877" alt="image" src="https://github.com/user-attachments/assets/a99feecc-4d6c-499d-b564-4444111b791f" />

Let's create instance now

<img width="1907" height="1031" alt="image" src="https://github.com/user-attachments/assets/6e1795b8-7efe-4b1a-86d8-ed1460aa9db5" />
<img width="1907" height="1035" alt="image" src="https://github.com/user-attachments/assets/b1319a5f-7c78-4306-b9cd-4b9d64289a2b" />
<img width="1907" height="1027" alt="image" src="https://github.com/user-attachments/assets/25cf855e-f066-40b6-8204-2b4faf4855f3" />
<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/7f385c59-3701-4509-8b4e-7d404dc4d35d" />
<img width="1912" height="977" alt="image" src="https://github.com/user-attachments/assets/309bf932-90b4-4a92-a67e-1beb16839935" />
<img width="1907" height="1036" alt="image" src="https://github.com/user-attachments/assets/8d7e0fe1-d1a5-4bef-aa8b-ad54d083098b" />
<img width="1905" height="1031" alt="image" src="https://github.com/user-attachments/assets/c78e6193-8261-493c-becc-8af6218b30e4" />
<img width="1915" height="1032" alt="image" src="https://github.com/user-attachments/assets/9a23726c-9c46-407b-be6a-9764a866e3cd" />
<img width="1902" height="1026" alt="image" src="https://github.com/user-attachments/assets/b5f7a2cf-5744-4eb5-b745-83f0ef058d21" />
<img width="1911" height="1030" alt="image" src="https://github.com/user-attachments/assets/8cc356ed-9d62-48f4-bb02-cc1641403327" />
<img width="1915" height="1036" alt="image" src="https://github.com/user-attachments/assets/aea2d2eb-834c-4aa1-82ac-5fb2dea1e52a" />
<img width="1907" height="1035" alt="image" src="https://github.com/user-attachments/assets/b6c3ad07-0dc4-4884-962b-a9ce2e413c2d" />
<img width="1911" height="1047" alt="image" src="https://github.com/user-attachments/assets/e90213fa-73e5-4c6c-a0a0-5ba1684441c7" />
<img width="1482" height="340" alt="image" src="https://github.com/user-attachments/assets/efe6ba57-d0f0-4edc-a13b-8707fc1f082f" />
<img width="1912" height="1027" alt="image" src="https://github.com/user-attachments/assets/b8c0cd72-117b-4e4a-a581-07fa04887362" />
<img width="1906" height="1025" alt="image" src="https://github.com/user-attachments/assets/537a5172-79cf-4160-9481-922e7015d370" />

Phase 2- Let's Create Fast Connect in OCI

<img width="1917" height="882" alt="image" src="https://github.com/user-attachments/assets/1b4fba3a-11db-4b17-af28-ccb4e5b550d9" />
<img width="1917" height="1002" alt="image" src="https://github.com/user-attachments/assets/7c395663-91cf-409f-b9dc-b8beff2c57b0" />
<img width="1917" height="986" alt="image" src="https://github.com/user-attachments/assets/2907e316-c4e4-45b4-859a-d89f81db33a6" />
<img width="1917" height="836" alt="image" src="https://github.com/user-attachments/assets/9e362010-7a1a-4635-a768-50d8b4385f2c" />

Below mentioned is our Partner Service Key which we can get from Azure ExpressRoute Circuit

<img width="1912" height="1030" alt="image" src="https://github.com/user-attachments/assets/0a07a320-e206-418b-bf3d-fe89ac066c52" />
<img width="1905" height="540" alt="image" src="https://github.com/user-attachments/assets/9c3661d4-4817-4e6b-a2d7-dc2fc8be9a84" />
<img width="1902" height="761" alt="image" src="https://github.com/user-attachments/assets/6c5d3090-435e-4f2f-a31c-322af22a680c" />
<img width="1910" height="991" alt="image" src="https://github.com/user-attachments/assets/f420fa23-5f8d-4eab-a7b4-36184c3b0c35" />
<img width="1916" height="985" alt="image" src="https://github.com/user-attachments/assets/d2f0614b-2818-4205-af24-8cabda83e3b8" />
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/603cf551-016d-4dfe-aafd-bcac6b849425" />

Explain BGP here

<img width="1917" height="1026" alt="image" src="https://github.com/user-attachments/assets/11e5b5d9-a0c2-4160-a554-e282188cd3d0" />
<img width="1917" height="937" alt="image" src="https://github.com/user-attachments/assets/c1166238-7771-42b7-abc8-c6feee17a4c0" />

Let's create connection for ExpressRoute in Azure as for OCI we have connections configured in Fastconnect

<img width="1916" height="1037" alt="image" src="https://github.com/user-attachments/assets/70092f7e-7959-468a-b34f-ec1ac1a70189" />
<img width="1902" height="1025" alt="image" src="https://github.com/user-attachments/assets/e1d5b7d4-92af-4599-a3ea-d6fcabc68365" />
<img width="1482" height="587" alt="image" src="https://github.com/user-attachments/assets/8ee49246-024e-4aad-9895-bb2036048d8d" />
<img width="1917" height="517" alt="image" src="https://github.com/user-attachments/assets/f67f0ff5-2ccc-4645-83af-1473e684890a" />
<img width="1906" height="1027" alt="image" src="https://github.com/user-attachments/assets/62a04eec-4282-4bd5-80b0-2e76b1b86953" />
<img width="1897" height="1032" alt="image" src="https://github.com/user-attachments/assets/189c5b7f-7378-4f69-b46a-c445709bd70b" />
<img width="1910" height="1032" alt="image" src="https://github.com/user-attachments/assets/f9d44920-9bc5-4d70-9c2d-3a5cbc5d510b" />

We can see Azure ExpressRoute connection has been created.

<img width="1912" height="1037" alt="image" src="https://github.com/user-attachments/assets/a3e30c4c-c890-4e0f-939c-38e7756eaf4a" />


<img width="1915" height="982" alt="image" src="https://github.com/user-attachments/assets/743eba67-6f8e-44d5-96fb-f9f9438effed" />


