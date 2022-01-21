The propulsion system passes compressed air through nozzles to generate thrust to allow the spacecraft platform to translate and rotate on the table. Air at 80 psi, delivered from the plumbing system discussed in Sec.~\ref{APPA_plumbing}, is expelled through air nozzles. At this pressure, the air nozzles are rated to produce 1.0 N of thrust. However, in practice it appears that this value is near 0.25 N. An experimental setup to accurately determine the thrust produced by each thruster is being developed by another student. The components specific to the propulsion system are listed in Table~\ref{tab:prop_parts}

\begin{table}
\centering
\caption{Part list for the propulsion system.}
\begin{tabular}{cccc}
\hline
Name & Manufacturer (Supplier if different) & Part Number & Quantity \\
\hline 
Air Nozzle & Silvent & MJ4 & 8 \\
Solenoid Valve & Peter Paul (Sempress Pneumatics) & 582W19DGM 12VDC & 8 \\ 
\hline
\end{tabular}
\label{tab:prop_parts}
\end{table}

The nozzle is attached to the output of the solenoid valve, using some spare tubing. Figure~\ref{fig:app_nozzle} shows the solenoid valve and nozzle assembly.

\begin{figure}[h!]
	\centering
	\includegraphics[width=0.5\linewidth]{figs/APP/nozzle}
	\caption[Solenoid valve attached to air nozzle.]{Solenoid valve attached to air nozzle. Note: This is not the typical solenoid valve, but the connection is identical.}
	\label{fig:app_nozzle}
\end{figure}

It is desirable to have the solenoid valve very close to the nozzle, such that when the valve is closed, only a small amount of air remains in the lines that is expelled as residual thrust. The thrusters are mounted with hot glue to the underside of the bus deck. Small cutouts have been machined into the bus deck where the nozzles expel their exhaust, as shown in Figure~\ref{fig:app_nozzle_hole}.

\begin{figure}[h!]
	\centering
	\includegraphics[width=0.5\linewidth]{figs/APP/nozzle_hole}
	\caption{Air nozzle holes in the spacecraft structure.}
	\label{fig:app_nozzle_hole}
\end{figure}

The plumbing used to deliver the 80 psi air to the nozzles is discussed in Section~\ref{APPA_plumbing}. The electronics used to actuate the solenoid valves is discussed in Section~\ref{APPA_transistors}.

\section{Plumbing} \label{APPA_plumbing}

Compressed air at 4500 psi is stored in small air tanks that are typically used for paintball/air gun applications. The method for filling the tanks is discussed in Sec.~\ref{APPA_refill}. This section discusses how the air from the tank is regulated and delivered to the air bearings and thrusters.
The components used are listed in Table~\ref{tab:plumbing_parts}.


\begin{table}
\centering
\caption{Part list for the plumbing system.}
\begin{tabular}{C{0.25\linewidth}C{0.25\linewidth}C{0.25\linewidth}C{0.25\linewidth}}
\hline
Name & Manufacturer (Supplier if different) & Part Number & Quantity \\
\hline 
Air Tank & Guerrilla & B00B1LOS3C & 1 \\
Air Tank Adapter & Ansgear.com & EMPIREUFABLACK & 1 \\
Steel Tubing to M 1/8'' NPT & MMC & 52215K439 & 1 \\ 
1/4'' Steel Tubing & MMC & 89895K411 & 2'' \\
Steel Tubing Cutter & MMC & 2751A12 & 1 \\
Steel Tubing to M 1/8" NPT Elbow & MMC & 52245K545 & 1 \\
Teflon Tape & MMC & 6802K11 & 1 \\
High Pressure Regulator & Swagelok & KCP1FLC2A2P10000 & 1 \\
Pressure Relief Valve (100 psi) & MMC & 5784T11 & 1 \\
Pressure Relief Valve Adapter & MMC & 4464K351 & 1 \\
Low Pressure Regulator & MMC & 3834T51 & 1 \\
Secondary Air Filter & MMC & 41575K61 & 1 \\
Pressure Gauge 0-160 psi (Nozzle line) & MMC & 4000K718 & 1 \\
Pressure Gauge 0-100 psi (Air Bearing line) & MMC & 4000K718 & 1 \\
Clear PVC Tubing & MMC & 1487T1 & 50 ft \\
1/8" PVC Tubing Tee with 1/8" M NPT & MMC & 5121K941 & 1 \\
1/8" PVC Tubing to 1/8" M NPT & MMC & 2808K22 & 2 \\
1/8" PVC Tubing Elbow & MMC & 2808K115 & 13 \\
1/8" PVC Tubing Tee & MMC & 5117K13 & 9 \\
1/8" PVC Tubing to 1/8" F NPT & MMC & 5121K511 & 2 \\
1/8" PVC Tubing to M 10-32 & MMC & 5117K83 & 20 \\
1/8" PVC Tubing Cross & MMC & 5463K93 & 1 \\
\hline
\end{tabular}
\label{tab:plumbing_parts}
\end{table}

Air is released from the air tank through the tank adapter, and flows through stainless steel tubing at 800 psi to the high pressure regulator, which regulates it to 80 psi, and is shown on the bottom pressure gauge. After the high pressure regulator, the air flows past a pressure relief valve that vents the lines if the pressure exceeds 100 psi (in the event that the high pressure regulator fails). Following this, the line is split. One line goes to the air bearings, and the other goes to the thrusters. The air bearing branch passes through a low pressure regulator which brings the pressure to 60 psi for the air bearings. The air then passes through an air filter to remove any ``last minute'' contaminants. Following this, the air passes through the air bearing solenoid valve and then branches off to the bearings themselves. The thruster branch immediately goes to the underside of the bus deck, where it branches off to all 8 solenoid valves. 

Many fittings are used. Figure~\ref{fig:app_top_flow} shows the air flow from the top of the bus deck, and Fig.~\ref{fig:app_bottom_flow} shows the air flow from the underside of the bus deck.

\begin{figure}[h!]
	\centering
	\includegraphics[width=\linewidth]{figs/APP/top_flow_annotated}
	\caption{Air flow on the top side of the bus deck.}
	\label{fig:app_top_flow}
\end{figure}

\begin{figure}[h!]
	\centering
	\includegraphics[width=\linewidth]{figs/APP/bottom_flow_annotated}
	\caption{Air flow on the underside of the bus deck.}
	\label{fig:app_bottom_flow}
\end{figure}

\subsection{Using PVC Fittings}
The flexible PVC tubing is attached to the various components using barbed fittings. Barbed fittings have a small raised edge that prevents the hose from coming detached from the fitting, shown in figure~\ref{fig:barbed}.

\begin{figure}[h!]
	\centering
	\includegraphics[width=0.3\linewidth]{figs/APP/barbed}
	\caption{A barbed fitting for use with the PVC tubing.}
	\label{fig:barbed}
\end{figure}

The procedure for attaching the PVC tubing to a fitting is as follows:
\begin{enumerate}
\item{Select the fitting you wish to use.}
\item{Cut a segment of tubing to the length required, using the wire cutters.}
\item{Apply some ``Amazing Goop'' to the fitting, making sure to apply this to only the exterior of the fitting, as shown in Figure~\ref{fig:fitting1}.}
\item{Manually push the segment of tubing onto the fitting. Use pliers if necessary, as shown in Figs.~\ref{fig:fitting2} and \ref{fig:fitting3}.}
\item{Allow the ``Goop'' to cure for 24 hours before supplying air.}
\item{To remove a tube from a fitting, the hose will be destroyed. Use the wire cutters to cut away at the hose, without damaging the fitting.}
\end{enumerate}

\begin{figure}[h!]
	\centering
	\subfigure[``Amazing Goop'' applied to the exterior of the fitting]{
	\includegraphics[height=4cm]{figs/APP/fitting_1}
	\label{fig:fitting1}
	}
	\subfigure[PVC tubing pushed on the fitting.]{
	\includegraphics[height=4cm]{figs/APP/fitting_2}
	\label{fig:fitting2}
	} \\
	\subfigure[PVC tubing fully secured on the fitting.]{
	\includegraphics[height=4cm]{figs/APP/fitting_3}
	\label{fig:fitting3}
	}
	\caption{The process of attaching PVC tubing to a fitting.}
	\label{fig:fitting}
\end{figure}

Note: Use teflon tape for all threaded fittings.

\noindent A schematic of the air flow is shown in Figure~\ref{fig:app_air_flow}.

\begin{figure}[]
\centering
\includegraphics[width=\textheight, angle = 90]{figs/chap3/flow_diagram}
\caption{Air flow diagram responsible for the on board propulsion and floatation systems.}
\label{fig:app_air_flow}
\end{figure}

\section{Solenoid Valve Actuation} \label{APPA_transistors}
To actuate the solendoid valves, MOSFET power transistors are used. MOSFETs have an extremely fast response time, and are very inexpensive. One MOSFET is used for each solenoid valve. Table~\ref{tab:app_transistors} lists the components used in the design of the solenoid control board. Figure~\ref{fig:transistor} shows the solenoid control board.

\begin{table}
\centering
\caption{Part list for the transistor board.}
\begin{tabular}{cccc}
\hline
Name & Manufacturer (Supplier if different) & Part Number & Quantity \\
\hline 
Transistors & NXP Semiconductors (Digikey) & 568-7512-5-ND & 9 \\
Push Terminals & TE Connectivity (Digikey) & A104596-ND & 21 \\
Signal Cable F & Tensility (Digikey) & 839-1103-ND & 1 \\
Signal Cable M & Tensility (Digikey) & 839-1054-ND & 1 \\
10 k$\Omega$ resistors & & & 9 \\
22 k$\Omega$ resistors & & & 9 \\
Breadboard & & & 1\\
\hline
\end{tabular}
\label{tab:app_transistors}
\end{table}

\begin{figure}[h!]
	\centering
	\includegraphics[width=0.5\linewidth]{figs/APP/transistor}
	\caption{The board of MOSFETs used to control the solenoid valves.}
	\label{fig:transistor}
\end{figure}

The digital signals from the on-board computer come to the transistor board through the signal cable on the right. The multicoloured wires run to the gate of each transistor. When the on-board computer applies a +3.3 V signal to the gate (the ground of the computer is connected to the source of the MOSFET), the Gate-Source Threshold voltage (1.7 V) is passed, and the MOSFET allows current to flow with nearly zero resistance. Through this mechanism, the MOSFET acts as a switch that is activated by the on-board computer.

In case of a MOSFET failure, it is desirable to protect the on-board computer from the 12 V line. Therefore, a 10 k$\Omega$ resistor is placed in series with the signal cable. Pulldown resistors of 22 k$\Omega$ are placed between the gate and the source pins, in order to allow the electrons to flow to ground when the on-board computer sends a Low signal.

Power flows through the solenoid and transistor circuitry as follows:
\begin{enumerate}
\item{+5 V and GND leave the 5 V regulator and power the on-board computer.}
\item{+12 V leaves the 12 V regulator and immediately goes to all solenoids.}
\item{The MOSFETs are downstream of the solenoids. Therefore, when current is not allowed to flow, there is a 12 V drop across the MOSFET. However, when current is allowed to flow, the 12 V drop is across the solenoid valve which causes it to open.}
\item{The source pin of the MOSFETs is connect to GND.}
\item{The on-board computer supplies the Gate with 0 or +3.3 V with respect to GND. When the High signal is supplied, the MOSFET acts as a short, and when the Low signal is applied, the MOSFET acts as a break in the circuit.}
\end{enumerate}

It should be noted that the source pins of all the MOSFETs used for switching the solenoids pass through another MOSFET before reaching the GND terminal on the 12 V regulator. This additional MOSFET is used for emergency stop purposes, discussed in Sec.~\ref{APPA_estop}. The air bearing MOSFET is exempt from the emergency stop circuit.
