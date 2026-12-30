# [735. Asteroid Collision](https://leetcode.com/problems/asteroid-collision/)

## Approach: Using Stack (Simulation)

### Intuition

- Use a vector as a stack to simulate asteroid collisions.
- Positive asteroids move right, while negative asteroids move left.
- A collision occurs only when a right-moving asteroid meets a left-moving asteroid.
- Therefore, a collision is possible only when the current asteroid is negative and the stack's top asteroid is positive.
- Compare the absolute values of both asteroids to determine which one survives.
- Continue resolving collisions until the current asteroid is destroyed or no more collisions are possible.

### Algorithm

1. Initialize an empty vector `ans` to act as a stack.
2. Traverse each asteroid in the input array.
3. Initialize `alive = true` for the current asteroid.
4. While the current asteroid is alive, negative, and the stack is not empty with a positive top:
   - If `abs(ans.back()) > abs(a)`, the top asteroid is larger, so destroy the current asteroid.
   - If `abs(ans.back()) < abs(a)`, the current asteroid is larger, so remove the top asteroid and continue checking for more collisions.
   - If both have equal sizes, remove the top asteroid and destroy the current asteroid.
5. If the current asteroid is still alive after resolving collisions, push it into the stack.
6. Return the resulting vector.

### Code
```cpp
class Solution {
public:
    vector<int> asteroidCollision(vector<int>& asteroids) {
        int n = asteroids.size();

        vector<int> ans;

        for(int a : asteroids) {
            bool alive = true;

            while(alive && a < 0 && !ans.empty() && ans.back() > 0) {
                if(abs(ans.back()) > abs(a)) {
                    alive = false;
                    break;
                }
                else if(abs(ans.back()) < abs(a)) {
                    ans.pop_back();
                }
                else {
                    ans.pop_back();
                    alive = false;
                    break;
                }
            }

            if(alive) {
                ans.push_back(a);
            }
        }

        return ans;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n) — Each asteroid is pushed into and popped from the stack at most once.
- **Space Complexity:** O(n) — In the worst case, all asteroids survive and are stored in the vector.

### Key Concepts

- **Stack:** Used to maintain surviving asteroids and resolve collisions.
- **Collision Condition:** A collision occurs only when `a < 0` and `ans.back() > 0`.
- **Absolute Value:** Compare asteroid sizes using `abs()`, ignoring their directions.
- **Repeated Collisions:** A single asteroid can destroy multiple previous asteroids.
- **Equal Size Collision:** Both asteroids are destroyed.
- **Alive Flag:** Tracks whether the current asteroid survives all collisions.
- **Simulation:** Process asteroids from left to right while maintaining the correct collision order.