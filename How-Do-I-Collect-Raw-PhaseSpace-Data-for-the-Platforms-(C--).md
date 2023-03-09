Sometimes it can be useful to simply collect raw positional data for the platforms without needing to rely on the platform computers and simply using C++. The simplest way to do this is to use the PhaseSpace_Server currently used to retrieve raw data, which it then sends out via UDP to all of the platforms. The C++ project is located at this link: https://www.dropbox.com/sh/0d5t0tp7i0umsmc/AAA2nrlK8wtYnJ_rRqDHSPyya?dl=0

The main function is divided into the system initialization and the data retrieval. When you open the project file and look to the main function, you will see the following code:

	if (argc < 2) {
		// print error message if no value is provided
		std::cerr << "Error: no frequency value provided" << std::endl;
		return 1; // exit program with error code
	}


	  WSADATA w;							/* Used to open windows connection */
	  unsigned short port_number = 31535;	/* Port number to use */
	  int a1, a2, a3, a4;					/* Components of address in xxx.xxx.xxx.xxx form */
	  int client_length;					/* Length of client struct */
	  int bytes_received = -1;				/* Bytes received from client */
	  SOCKET sd;							/* Socket descriptor of server */
	  struct sockaddr_in server;			/* Information about the server */
	  struct sockaddr_in client;			/* Information about the client */
	  char platformID[BUFFER_SIZE];			/* Where to store received data */
	  struct hostent *hp;					/* Information about this computer */
	  char host_name[256];				    /* Name of the server */
	  double dataPacket[16] = { 0 };		/* Create array for data storage */
	  clock_t start;
	  double duration;
