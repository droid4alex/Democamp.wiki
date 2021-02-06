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
        description: "Ongoing system updates"
      },
      2: {
        id: 2,
        title: "Customer outreach",
        description: "Gather valued customers and feedback"
      },
    },
    todos:{
      1: {
        id: 1,
        title: "Recruitment",
        body: "Hire necessary team members",
        status: false,
        project_id: 1,
        assignee_id: 2
      },
      2: {
        id: 2,
        title: "Decide on office expenses",
        body: "Do we need to set aside more budget for office items?",
        status: false,
        project_id: 2,
        assignee_id: 1
      },
  },
    posts:{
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
        post_id: 1,
        author_id: 2
    },
      2: {
        id: 2,
        body: "Company is doing fine, I'm worried about my own finances!",
        post_id: 2,
        author_id: 1
    },
  },
  ui:{
    loading: true/false
  },
  errors:{
    session: ["Invalid email or password"]
  },
  session: {
    currentUserId: 1
  }
}