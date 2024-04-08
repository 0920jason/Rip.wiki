import time

class CookieClicker:
    def __init__(self):
        self.cookies = 0
        self.cps = 1_000_000_000_000  # cookies per second (auto-generation)

    def click_cookie(self):
        self.cookies += 1
        print(f"You clicked a cookie! Total cookies: {self.cookies}")

    def buy_upgrade(self):
        upgrade_cost = self.cps * 10
        if self.cookies >= upgrade_cost:
            self.cookies -= upgrade_cost
            self.cps += 1_000_000_000_000
            print(f"Upgrade purchased! CPS is now: {self.cps}. Cookies left: {self.cookies}")
        else:
            print(f"Not enough cookies to buy upgrade. You need {upgrade_cost - self.cookies} more cookies.")

    def run_game(self):
        try:
            while True:
                print(f"Total cookies: {self.cookies}. CPS: {self.cps}")
                print("Enter 'click' to click a cookie, 'buy' to buy an upgrade, or 'exit' to exit.")
                action = input("What would you like to do? ")
                if action == 'click':
                    self.click_cookie()
                elif action == 'buy':
                    self.buy_upgrade()
                elif action == 'exit':
                    print("Thanks for playing!")
                    break
                else:
                    print("Invalid action.")
                self.cookies += self.cps
                time.sleep(1)
        except KeyboardInterrupt:
            print("\nGame interrupted. Final cookie count:", self.cookies)

# 遊戲開始
game = CookieClicker()
game.run_game()