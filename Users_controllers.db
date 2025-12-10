class UsersController
  USERS = [
    { id: 1, name: "Denys" },
    { id: 2, name: "Nazar" }
  ]

  def delete_user(id, confirm)
    return "Deletion canceled" unless confirm.downcase == "yes"

    user = USERS.find { |u| u[:id] == id }
    return "User not found" unless user

    USERS.delete(user)
    "User with ID #{id} deleted."
  end
end
