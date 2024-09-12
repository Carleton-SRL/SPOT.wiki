`// example_rigid1.cc -*- C++ -*-`
`// simple rigid tracking program`

`/***`
`Copyright (c) PhaseSpace, Inc 2017`

`THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR`
`IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS`
`FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL PHASESPACE, INC`
`BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF`
`CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE`
`SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.`
`***/`

`#pragma comment (lib, "wsock32.lib")`
`#define _CRT_SECURE_NO_WARNINGS`
`#include <stdio.h>`
`#include <stdlib.h>`
`#include <string.h>`
`#include <ws2tcpip.h>`
`#include <winsock2.h>`
`#include <Windows.h>`
`#include <time.h>`
`#include <chrono>`
`#include <thread>        // For multithreading`
`#include <iostream>`
`#include <vector>`
`#include <cstring>`
`#include <unordered_map>`
`#include <fstream>`
`#include <sstream>`
`#include <cmath>`

`#include "owl.hpp"`

`using namespace std;`

`typedef std::chrono::high_resolution_clock Clock;`

`void sendDataToClients(SOCKET sd, sockaddr_in multicastAddr, const double* dataPacket) {`
    `sendto(sd, (char*)dataPacket, sizeof(dataPacket), 0, (struct sockaddr*)&multicastAddr, sizeof(multicastAddr));`
`}`

`int main(int argc, const char **argv)`
`{`
    `if (argc < 2) {`
        `std::cerr << "Error: no frequency value provided" << std::endl;`
        `return 1;`
    `}`

    `WSADATA w;`
    `unsigned short port_number = 31535;`
    `SOCKET sd;`
    `struct sockaddr_in server;`
    `struct sockaddr_in multicastAddr;`
    `double dataPacket[10] = { 0 };`
    `double duration;`
    `const double TWO_PI = 2.0 * 3.14159265358979323846;`
    `const double M_PI = 3.14159265358979323846;`

    `if (WSAStartup(0x0101, &w) != 0) {`
        `std::cerr << "Could not open Windows connection." << std::endl;`
        `::exit(0);`
    `}`

    `sd = socket(AF_INET, SOCK_DGRAM, 0);`
    `if (sd == INVALID_SOCKET) {`
        `std::cerr << "Could not create socket." << std::endl;`
        `WSACleanup();`
        `::exit(0);`
    `}`

    `memset((void*)&server, '\0', sizeof(struct sockaddr_in));`
    `server.sin_family = AF_INET;`
    `server.sin_port = htons(port_number);`
    `server.sin_addr.S_un.S_un_b.s_b1 = 192;`
    `server.sin_addr.S_un.S_un_b.s_b2 = 168;`
    `server.sin_addr.S_un.S_un_b.s_b3 = 1;`
    `server.sin_addr.S_un.S_un_b.s_b4 = 104;`

    `if (bind(sd, (struct sockaddr*)&server, sizeof(struct sockaddr_in)) == -1) {`
        `std::cerr << "Could not bind name to socket." << std::endl;`
        `closesocket(sd);`
        `WSACleanup();`
        `::exit(0);`
    `}`

    `/* Set up the multicast address (option 3) */`
    `memset(&multicastAddr, 0, sizeof(multicastAddr));`
    `multicastAddr.sin_family = AF_INET;`
    `multicastAddr.sin_addr.s_addr = inet_addr("239.0.0.1"); // Multicast group`
    `multicastAddr.sin_port = htons(31534); // Port`

    `string address = "192.168.1.109";`
    `OWL::Context owl;`
    `OWL::Markers markers;`
    `OWL::Rigids rigids;`

    `std::unordered_map<std::string, std::string> tracker_positions;`
    `// Default positions (abbreviated)`
    `tracker_positions["tracker_id_RED_5_pos_string"] = "pos=125.509767,143.875167,0";`
    `// Rest of the positions...`

    `if (owl.open(address) <= 0 || owl.initialize() <= 0) return 0;`

    `uint32_t tracker_id_RED = 0;`
    `owl.createTracker(tracker_id_RED, "rigid", "RED_rigid");`
    `owl.assignMarker(tracker_id_RED, 5, "5", tracker_positions["tracker_id_RED_5_pos_string"]);`
    `// Assign other markers...`

    `owl.frequency(atoi(argv[1]));`

    `owl.streaming(1);`
    `auto t1 = Clock::now();`

    `// Main loop`
    `while (owl.isOpen() && owl.property<int>("initialized"))`
    `{`
        `const OWL::Event* event = owl.nextEvent(1000);`
        `if (!event) continue;`

        `if (event->type_id() == OWL::Type::ERROR) {`
            `break;`
        `}`
        `else if (event->type_id() == OWL::Type::FRAME) {`
            `if (event->find("rigids", rigids) > 0) {`
                `for (OWL::Rigids::iterator r = rigids.begin(); r != rigids.end(); r++) {`
                    `if (r->cond > 0) {`
                        `auto t2 = Clock::now();`
                        `duration = std::chrono::duration_cast<std::chrono::nanoseconds>(t2 - t1).count();`
                        `dataPacket[0] = duration * 0.000000001;`

                        `if (r->id == 0) {`
                            `static double prevRawAngle0 = 0.0;`
                            `static double accumulatedAngle0 = 0.0;`
                            `dataPacket[1] = r->pose[0];`
                            `dataPacket[2] = r->pose[1];`

                            `double rawAngle = atan2(2 * r->pose[4] * r->pose[5] + 2 * r->pose[3] * r->pose[6],`
                                `2 * r->pose[3] * r->pose[3] - 1 + 2 * r->pose[4] * r->pose[4]);`
                            `double angleDifference = rawAngle - prevRawAngle0;`

                            `if (angleDifference <= -M_PI)`
                                `angleDifference += TWO_PI;`
                            `else if (angleDifference > M_PI)`
                                `angleDifference -= TWO_PI;`

                            `accumulatedAngle0 += angleDifference;`
                            `prevRawAngle0 = rawAngle;`
                            `dataPacket[3] = accumulatedAngle0;`
                        `}`
                        `// Similar logic for other trackers (ID 2, 3)...`
                    `}`
                `}`

                `// 1. Batch send to all clients (using UDP Multicast)`
                `auto send_start = Clock::now();`

                `// Send data in a separate thread (2. Multithreading)`
                `std::thread sendThread(sendDataToClients, sd, multicastAddr, dataPacket);`
                `sendThread.join();`

                `auto send_end = Clock::now();`
                `auto send_duration = std::chrono::duration_cast<std::chrono::microseconds>(send_end - send_start).count();`
                `std::cout << "Time taken to send data: " << send_duration << " microseconds" << std::endl;`
            `}`
        `}`
    `}`

    `owl.done();`
    `owl.close();`
    `return 0;`
`}`
