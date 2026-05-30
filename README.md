async function fetchUserData(userIds) {
    const users = [];

    userIds.forEach(async (id) => {
        const response = await fetch(`/api/users/${id}`);
        const data = await response.json();
        users.push(data);
    });

    return users;
}
