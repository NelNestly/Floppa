export default {
  async fetch(request) {
    const url = new URL(request.url);
    const imgUrl = "https://i.pinimg.com/736x/03/82/b0/0382b061af5094844af16c13909bdedf.jpg";

    if (url.pathname === "/app/assistente/7788999665555" || url.pathname === "/app/assistente/7788999665555/") {
      return Response.redirect(imgUrl, 302);
    }

    return new Response("Not found", { status: 404 });
  },
};
