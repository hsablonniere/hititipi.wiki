requestTimestamp: Date.now(),
      requestId: getRandomId(),
      // requestIps: getRequestIps(nodeRequest.socket.remoteAddress, requestHeaders),
      // requestHttpVersion: nodeRequest.httpVersionMajor,
      requestMethod: nodeRequest.method,
      requestUrl: getRequestUrl(nodeRequest.url ?? '/', requestHeaders),
      requestHeaders,
      requestBody: nodeRequest,
      responseHeaders: new Headers(),
      // writeEarlyHints(hints) {
      //   return new Promise((resolve) => {
      //     nodeResponse.writeEarlyHints(hints, resolve);
      //   });
      // },