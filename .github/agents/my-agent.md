# agent.py

import time

class CustomAgent:
    def __init__(self, name):
        self.name = name
        self.commands = {
            "greet": self.greet,
            "time": self.show_time,
            "help": self.show_help
        }

    def greet(self):
        return f"Hello! I am {self.name}, your custom agent."

    def show_time(self):
        return f"Current time: {time.ctime()}"

    def show_help(self):
        return "Commands available: greet, time, help"

    def run(self):
        print("Agent started! Type 'exit' to stop.")
        while True:
            cmd = input("Enter command: ").lower()
            if cmd == "exit":
                print("Agent stopped!")
                break
            elif cmd in self.commands:
                print(self.commands[cmd]())
            else:
                print("Unknown command. Type 'help' for options
