Sometimes it can be useful to simply collect raw positional data for the platforms without needing to rely on the platform computers and simply using C++. The simplest way to do this is to use the PhaseSpace_Server currently used to retrieve raw data, which it then sends out via UDP to all of the platforms. The C++ project is located at this link: https://www.dropbox.com/sh/0d5t0tp7i0umsmc/AAA2nrlK8wtYnJ_rRqDHSPyya?dl=0

The main function is divided into the system initialization and the data retrieval. When you open the project file and look to the main function, you will see the code below. This code starts by checking that the user provided an input when the executable was run. This input is the desired sample rate for the data, which can be run at any integer frequency up to 960 Hz. The rest of this code block simply initializes any required variables - see the comments next to each variable for a description of it's purpose.

	if (argc < 2) {
		// print error message if no value is provided
		std::cerr << "Error: no frequency value provided" << std::endl;
		return 1; // exit program with error code
	}

	WSADATA w;				/* Used to open windows connection */
	unsigned short port_number = 31535;	/* Port number to use */
	int a1, a2, a3, a4;			/* Components of address in xxx.xxx.xxx.xxx form */
	int client_length;			/* Length of client struct */
	int bytes_received = -1;		/* Bytes received from client */
	SOCKET sd;				/* Socket descriptor of server */
	struct sockaddr_in server;		/* Information about the server */
	struct sockaddr_in client;		/* Information about the client */
	char platformID[BUFFER_SIZE];		/* Where to store received data */
	struct hostent *hp;			/* Information about this computer */
	char host_name[256];			/* Name of the server */
	double dataPacket[16] = { 0 };		/* Create array for data storage */
	clock_t start;
	double duration;

The next code block is used to establish a connection between the PhaseSpace computer and the ground station computer. The ground station does NOT need to be the lab computer - simply change the IP address for 'a1'-'a4' to match your laptop's IP address and you can run this on any computer. In brief, this code block opens a windows connection at the IP address provided, starts running the server on said IP address, and binds the socket. At this point, all of this code is C++ wireless communication code and is not strictly related to the PhaseSpace computer.

	/* Below is the IP address for the groundstation computer. In this version, 
	it has been set to my laptop. This will have to be changed for any new groundstation. */
	a1 = 192;
	a2 = 168;
	a3 = 0;
	a4 = 104;

	/* Open windows connection */
	if (WSAStartup(0x0101, &w) != 0)
	{
		fprintf(stderr, "Could not open Windows connection.\n");
		::exit(0);
	}

	/* Open a datagram socket */
	sd = socket(AF_INET, SOCK_DGRAM, 0);

	u_long mode = 1;  
	ioctlsocket(sd, FIONBIO, &mode); 

	if (sd == INVALID_SOCKET)
	{
		fprintf(stderr, "Could not create socket.\n");
	  
		WSACleanup();
		::exit(0);
	}

	/* Clear out server struct */
	memset((void *)&server, '\0', sizeof(struct sockaddr_in));

	/* Set family and port */
	server.sin_family = AF_INET;
	server.sin_port = htons(port_number);

	server.sin_addr.S_un.S_un_b.s_b1 = (unsigned char)a1;
	server.sin_addr.S_un.S_un_b.s_b2 = (unsigned char)a2;
	server.sin_addr.S_un.S_un_b.s_b3 = (unsigned char)a3;
	server.sin_addr.S_un.S_un_b.s_b4 = (unsigned char)a4;

	/* Print out server information */
	printf("Server running on %u.%u.%u.%u\n", (unsigned char)server.sin_addr.S_un.S_un_b.s_b1,
		(unsigned char)server.sin_addr.S_un.S_un_b.s_b2,
		(unsigned char)server.sin_addr.S_un.S_un_b.s_b3,
		(unsigned char)server.sin_addr.S_un.S_un_b.s_b4);
	printf("Press CTRL + C to quit\n");

	/* Bind address to socket */
	if (bind(sd, (struct sockaddr *)&server, sizeof(struct sockaddr_in)) == -1)
	{
		fprintf(stderr, "Could not bind name to socket.\n");
	  
		closesocket(sd);
		WSACleanup();
		::exit(0);
	  
	}

This small snippet of code initializes the clients. Generally speaking this is only used for the experiments, as this code is required to send the data packet over UDP.

	client_length = (int)sizeof(struct sockaddr_in);

	/* Below is the IP address for the UDP client. */
	std::vector<std::string> client_addresses = { "192.168.0.100", "192.168.0.101", "192.168.0.102" };

	// set up sockaddr_in struct for wireless computer
	client.sin_family = AF_INET;
	client.sin_port = htons(31534); // use port 1234 on wireless computer
