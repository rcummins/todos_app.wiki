```JavaScript
{
  todos: {
    1: {
      id: 1,
      user_id: 1,
      title: "bake cake",
      body: "vanilla with buttercream frosting",
      done: false,
    }
  },
  steps: {
    1: {
      id: 1,
      todo_id: 1,
      title: "mix batter",
      body: "using electric mixer",
      done: false,
    }
  }
  todoErrors: ["Title can't be blank", "Body can't be blank"],
  stepErrors: {
    1: {
      todo_id: 1,
      errors: ["Title can't be blank", "Body can't be blank"]
    }
  },
  session: {
    currentUser: {
      id: 1,
      username: "renata"
    }
  }
  sessionErrors: ["Username can't be blank", "Password is too short (minimum is 6 characters)"]
}
```