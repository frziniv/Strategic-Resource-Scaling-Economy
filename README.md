# Strategic-Resource-Scaling-Economy
# UltOptimizer.py

class UltOptimizer:
    def __init__(self):
        self.MIN_TARGETS_FOR_ULT = 3  # Minimum enemies needed to trigger
        self.AGENT_HP_CRITICAL = 20.0 # Emergency trigger threshold

    def evaluate_ult_trigger(self, enemies_in_range: int, agent_hp: float) -> bool:
        """
        Evaluates if the current situation justifies using the Ultimate Ability.
        """
        # Condition 1: High-value opportunity (Multiple enemies)
        if enemies_in_range >= self.MIN_TARGETS_FOR_ULT:
            print(f"[ULT-LOGIC] High-value target density: {enemies_in_range}. RECOMMENDED.")
            return True
        
        # Condition 2: Emergency survival
        if agent_hp <= self.AGENT_HP_CRITICAL:
            print("[ULT-LOGIC] Emergency state! Using Ult for survival/counter.")
            return True
            
        return False

# Example Usage
if __name__ == "__main__":
    optimizer = UltOptimizer()
    # Scenario: Only 1 enemy, health is good.
    should_fire = optimizer.evaluate_ult_trigger(enemies_in_range=1, agent_hp=85.0)
    print(f"Should use Ultimate? {'YES' if should_fire else 'NO (Save for later)'}")
