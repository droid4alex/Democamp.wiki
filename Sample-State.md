```js
{
  entities:{
    users:{
      1: {
        id: 1,
        name: "Alex Lang",
        email: "test5000@gmail.com",
        role: "tester #1"
      },
      2: {
        id: 2,
        name: "Jane Anderson",
        email: "jdoe9182@gmail.com",
        role: "CEO"
      },
    },
    projects:{
      1: {
        id: 1,
        title: "Update system",
        description: "Ongoing system updates",
        owner_id: 1
      },
      2: {
        id: 2,
        title: "Customer outreach",
        description: "Gather valued customers and feedback",
        owner_id: 2
      },
    },
    teams:{
      1: {
        id: 1,
        project_id: 1
      },
      2: {
        id: 2,
        project_id: 2
      },
    },
    todos:{
      1: {
        id: 1,
        title: "Recruitment",
        status: false,
        project_id: 1,
        assignee_id: 2
      },
      2: {
        id: 2,
        title: "Decide on office expenses",
        status: false,
        project_id: 2,
        assignee_id: 1
      },
  },
    messages:{
      1: {
        id: 1,
        title: "Who to recruit?",
        body: "We need more team members!",
        project_id: 1,
        author_id: 1
      },
      2: {
        id: 2,
        title: "Budget",
        body: "Lets discuss our overall financial situation",
        project_id: 2,
        author_id: 2
      },
    },
    replies:{
      1: {
        id: 1,
        body: "Found a potential new advisor, I will draft the interview questions",
        message_id: 1,
        author_id: 2
    },
      2: {
        id: 2,
        body: "Company is doing fine, I'm worried about my own finances!",
        message_id: 2,
        author_id: 1
    },
  },
  ui:{
    loading: true/false
  },
  errors:{
    login: ["Invalid email or password"]
  },
  session: {
    currentUserId: 1
  }
}