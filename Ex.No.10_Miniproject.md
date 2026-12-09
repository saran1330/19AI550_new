# Ex.No: 10  Implementation of 3D Game with AI Pathfinding
### DATE: 08/12/2026                                                                       
### REGISTER NUMBER : 212225240138
### AIM: 
To develop a 3D obstacle-chase game using the Unity game engine and implement autonomous enemy movement using Unity's NavMesh AI technology.
### Algorithm:
```
1.Open Unity Hub and create a new 3D Core project.

2.Create a 3D Plane to serve as the ground and add 3D Cubes to act as obstacles and walls.

3.Create two 3D objects: a Player (Capsule/Sphere) and an Enemy (Cube/Capsule) with distinct materials/colors.

4.Select the ground plane and static obstacles, mark them as Navigation Static, and bake the NavMesh via the Navigation window (Window > AI > Navigation) so the AI recognizes walkable areas.

5.Attach a NavMeshAgent component to the Enemy GameObject to enable pathfinding.

6.Attach a Rigidbody component to the Player GameObject and create a C# script (PlayerController.cs) to handle keyboard input (WASD / Arrow keys) for movement.

7.Create a C# script (EnemyAI.cs) that references the UnityEngine.AI namespace and continuously sets the NavMeshAgent's destination to the Player's current transform position.

8.Press Play in the Unity Editor to test player movement and verify that the Enemy dynamically navigates around obstacles to pursue the Player.
```  
### Program:

#### 1.PlayerController.cs (Attach to Player)
```
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    public float moveSpeed = 6f;
    private Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    void FixedUpdate()
    {
        float moveHorizontal = Input.GetAxis("Horizontal");
        float moveVertical = Input.GetAxis("Vertical");

        Vector3 movement = new Vector3(moveHorizontal, 0.0f, moveVertical);
        rb.MovePosition(transform.position + movement * moveSpeed * Time.fixedDeltaTime);
    }
}
```
#### 2. EnemyAI.cs (Attach to Enemy)
```

using UnityEngine;
using UnityEngine.AI;

public class EnemyAI : MonoBehaviour
{
    public Transform playerTarget;
    private NavMeshAgent agent;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
    }

    void Update()
    {
        if (playerTarget != null)
        {
            agent.SetDestination(playerTarget.position);
        }
    }
}
```
### Output:

<img width="1547" height="996" alt="image" src="https://github.com/user-attachments/assets/fe943de1-ddf6-4809-a338-f8cf8a4e9492" />

### Result:
Thus the game was developed using Unity and adopted NavMesh Pathfinding AI technology.
